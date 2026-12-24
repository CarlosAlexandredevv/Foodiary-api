# Foodiary API

Serverless AWS backend for logging meals and estimating their nutritional content from audio recordings and photos. Clients authenticate with JWT, upload media directly to S3 through a presigned URL, and poll meal records while an asynchronous worker transcribes audio, analyzes images, and writes structured food data to PostgreSQL.

The companion web client lives at [Foodiary-front](https://github.com/CarlosAlexandredevv/Foodiary-front).

## Overview

Foodiary API exposes a small HTTP API for account creation, sign-in, profile retrieval, and meal lifecycle operations. A meal starts when an authenticated client requests an upload URL for `audio/m4a` or `image/jpeg`. After the object lands in S3, the service enqueues a processing job. The worker loads the file, calls Google Gemini, and stores a meal name, icon, and per-food estimates for calories, proteins, carbohydrates, and fats.

Text is part of the analysis path, not a public meal-creation input. Audio is transcribed to Portuguese text first; that transcription is then sent to Gemini for nutritional extraction. Photo meals are analyzed from the image itself. Meal creation accepts only the two file types above.

On signup, the API also computes daily calorie, protein, carbohydrate, and fat goals from the user's goal (`lose`, `maintain`, `gain`), gender, birth date, height, weight, and activity level, and stores those values on the user record.

## Architecture Diagram

```mermaid
flowchart LR
  Client["Client"]
  APIGW["API Gateway HTTP API"]
  HttpLambdas["HTTP Lambdas<br/>Node.js 22 / arm64"]
  S3["S3 UploadsBucket"]
  S3Event["S3 ObjectCreated"]
  FileUploaded["fileUploadedEvent Lambda"]
  SQS["SQS meals-queue"]
  DLQ["SQS meals-queue-dlq"]
  Worker["processMeal Lambda"]
  Gemini["Google Gemini"]
  Neon["Neon PostgreSQL<br/>via Drizzle ORM"]

  Client -->|"HTTPS JSON"| APIGW
  APIGW --> HttpLambdas
  HttpLambdas -->|"read / write users and meals"| Neon
  HttpLambdas -->|"presigned PUT URL"| Client
  Client -->|"direct media upload"| S3
  S3 --> S3Event
  S3Event --> FileUploaded
  FileUploaded -->|"SendMessage { fileKey }"| SQS
  SQS -->|"batchSize: 1"| Worker
  SQS -->|"maxReceiveCount: 1"| DLQ
  Worker -->|"GetObject / presigned GET"| S3
  Worker -->|"audio transcription,<br/>image and text analysis"| Gemini
  Worker -->|"status, name, icon, foods"| Neon
```

HTTP handlers and the worker share one Lambda execution role defined in `serverless.yml`. Region is `us-east-1`. Functions are packaged individually and bundled with esbuild (`minify: true`, `sourcemap: false`).

## Endpoints & Async Pipeline

### HTTP API

API Gateway HTTP API routes are declared in `serverless.yml`. Protected routes expect `Authorization: Bearer <token>`. Tokens are JWTs signed with `JWT_SECRET`, carry `sub` as the user id, and expire in 3 days.

| Method | Path | Auth | Behavior |
| --- | --- | --- | --- |
| `POST` | `/signup` | No | Validates profile and account fields with Zod, rejects duplicate emails with `409`, hashes the password with bcrypt (`cost` 8), stores computed nutrition goals, returns `201` with `accessToken`. |
| `POST` | `/signin` | No | Validates email and password (min. 8 chars), returns `200` with `accessToken` or `401` for invalid credentials. |
| `GET` | `/me` | JWT | Returns the authenticated user's `id`, `email`, `name`, `calories`, `proteins`, `carbohydrates`, and `fats`. |
| `POST` | `/meals` | JWT | Accepts `{ "fileType": "audio/m4a" \| "image/jpeg" }`, inserts a meal with status `uploading`, returns `201` with `mealId` and a 10-minute presigned S3 `uploadURL`. |
| `GET` | `/meals` | JWT | Requires query param `date` as an ISO date. Returns meals for that UTC day with status `success` (`id`, `foods`, `createdAt`, `icon`, `name`). |
| `GET` | `/meals/{mealId}` | JWT | Returns the meal owned by the caller, including `status`. Invalid UUID yields `400`. Missing or foreign meals currently return `200` with an empty `meal` value. |

Signup body shape:

```json
{
  "goal": "lose | maintain | gain",
  "gender": "male | female",
  "birthDate": "YYYY-MM-DD",
  "height": 170,
  "weight": 70,
  "activityLevel": 1,
  "account": {
    "name": "Ada",
    "email": "ada@example.com",
    "password": "********"
  }
}
```

`activityLevel` is an integer from 1 to 5. Goal calculation uses the Harris–Benedict BMR equations, activity multipliers `1.2 / 1.375 / 1.55 / 1.725 / 1.9`, and a ±500 kcal adjustment for `gain` / `lose`. Protein is `weight * 2` g, fat is `weight * 0.9` g, and carbohydrates fill the remaining calories.

Request validation failures return `400` with Zod issues. Protected handlers return `401` with `{ "error": "Invalid access token." }` when the header is missing or the JWT is invalid.

### Meal processing pipeline

1. `POST /meals` generates a UUID object key (`<uuid>.m4a` or `<uuid>.jpg`), creates a presigned `PutObject` URL for `BUCKET_NAME` valid for 600 seconds, and inserts a `meals` row: `status = uploading`, empty `name` / `icon`, `foods = []`, `inputType` of `audio` or `picture`.
2. The client uploads the file to S3 with that URL. Media bytes do not pass through the create-meal Lambda.
3. S3 emits `s3:ObjectCreated:*` on `UploadsBucket`. `fileUploadedEvent` publishes `{ "fileKey": "<object key>" }` to `MEALS_QUEUE_URL`.
4. `processMeal` consumes `meals-queue` with `batchSize: 1`. It loads the meal by `inputFileKey`. If the meal is missing, it throws. If status is already `success` or `failed`, it returns without work.
5. Status is set to `processing`.
   - **Audio:** the worker downloads the object with `GetObject`, transcribes it with Gemini (`gemini-1.5-flash`, prompt asks for Portuguese transcription), then asks Gemini (`gemini-2.0-flash-exp`) to extract meal name, icon, and foods from that text.
   - **Picture:** the worker creates a 600-second presigned `GetObject` URL, fetches the image, and asks Gemini (`gemini-2.0-flash-exp`) to extract the same JSON shape from the photo.
6. On success, the row is updated to `status = success` with `name`, `icon`, and `foods`. On failure, the worker logs the error and sets `status = failed`. The catch block does not rethrow, so a handled processing error does not fail the SQS invocation.

`foods` is stored as JSON. The Gemini prompts request objects with `name`, `quantity`, `calories`, `carbohydrates`, `proteins`, and `fats`.

### Data model

Drizzle schema in `src/db/schema.ts`, PostgreSQL dialect, Neon HTTP driver (`drizzle-orm/neon-http`).

**`users`**

- `id` UUID PK, `name`, unique `email`, `password`
- `goal`, `gender`, `birth_date`, `height`, `weight`, `activity_level`
- computed `calories`, `proteins`, `carbohydrates`, `fats`

**`meals`**

- `id` UUID PK, `user_id` FK to `users` with `ON DELETE CASCADE`
- `status` enum: `uploading`, `processing`, `success`, `failed`
- `input_type` enum: `audio`, `picture`
- `input_file_key`, `name`, `icon`, `foods` (JSON), `created_at`

There are no migration files in the repository. `drizzle.config.ts` points Drizzle Kit at `src/db/schema.ts` and reads `DATABASE_URL`.

## AWS & Security Decisions

**Serverless Framework.** `serverless.yml` is the infrastructure source of truth: HTTP API routes, S3 bucket, SQS queue and DLQ, Lambda runtime, environment injection, and IAM statements. Service name is `foodiary-api`.

**Lambda on Node.js 22 and `arm64`.** All functions use `runtime: nodejs22.x` and `architecture: arm64`.

**Presigned S3 uploads.** `CreateMealController` signs a `PutObject` URL so the client writes audio or JPEG bytes straight to S3. The API only allocates the meal record and the object key. That keeps large payloads off API Gateway and the create-meal function. The worker still reads objects from S3 during analysis: audio is downloaded into the Lambda, and images are fetched through a short-lived GET URL.

**IAM in `serverless.yml`.** The provider role statements are limited to:

- `s3:PutObject` and `s3:GetObject` on `${UploadsBucket.Arn}/*`
- `sqs:SendMessage` on `MealsQueue`

The S3 and SQS event sources are attached in the same file. The queue uses `VisibilityTimeout: 60` and a redrive policy to `meals-queue-dlq` after `maxReceiveCount: 1`.

**JWT authentication.** Sign-in and sign-up issue access tokens. Protected handlers parse `Authorization`, verify the token with `jsonwebtoken`, and scope meal reads to the token subject. Passwords are stored only as bcrypt hashes. There is no refresh-token flow and no API Gateway JWT authorizer; verification happens inside each protected Lambda.

**Bucket and queues.** The uploads bucket name is `foodiary-carlosalexandredevv-teste`. Queues are named `meals-queue` and `meals-queue-dlq`. The S3 notification uses `existing: true` and `forceDeploy: true`.

## Tech Stack

Runtime and libraries declared in `package.json` and used by the application:

| Area | Choice |
| --- | --- |
| Language | TypeScript |
| Compute / HTTP | AWS Lambda, API Gateway HTTP API, Serverless Framework |
| Local HTTP | `serverless-offline` (`npm run dev`) |
| Object storage | Amazon S3, `@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner` |
| Queue | Amazon SQS, `@aws-sdk/client-sqs` |
| AI | `@google/generative-ai` (Gemini) |
| Database | Neon PostgreSQL, `@neondatabase/serverless`, `drizzle-orm`, `drizzle-kit` |
| Auth | `jsonwebtoken`, `bcryptjs` |
| Validation | `zod` |
| Config | `dotenv` (Drizzle Kit config) |

`openai` is listed in `package.json` dependencies and is not imported by the current source. Application AI calls go through Gemini in `src/services/ai.ts`.

## Environment Variables & Local/Deploy Commands

### Variables

Set these in the shell (or a local `.env` file, which is gitignored) before deploy or local runs that need them. `serverless.yml` injects the first three into every function:

| Variable | Source | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | deployer environment | Neon PostgreSQL connection string. Also required by `drizzle.config.ts`. |
| `JWT_SECRET` | deployer environment | HMAC secret for signing and verifying access tokens. |
| `GEMINI_API_KEY` | deployer environment | Google Generative AI API key. |
| `BUCKET_NAME` | `!Ref UploadsBucket` | Uploads bucket. Used for presigned URLs and `GetObject`. |
| `MEALS_QUEUE_URL` | `!Ref MealsQueue` | Queue URL used by `fileUploadedEvent`. |

`BUCKET_NAME` and `MEALS_QUEUE_URL` are produced by the stack; they are not expected as external secrets.

### Commands present in the repository

Install dependencies:

```bash
npm install
```

Start the local HTTP API with handler reload:

```bash
npm run dev
```

That script runs `serverless offline start --reloadHandler`. `serverless-offline` is a devDependency. The Serverless Framework CLI itself is not listed in `package.json`; deploy and offline both assume it is available in the environment.

Drizzle Kit is a devDependency and is configured in `drizzle.config.ts`. The repository does not define npm scripts for generate, migrate, or push, and it does not ship SQL migrations.

There is no deploy script, Dockerfile, or CI workflow in the repository. A stack deploy is done with the Serverless Framework against `serverless.yml` after `DATABASE_URL`, `JWT_SECRET`, and `GEMINI_API_KEY` are set.

## Trade-offs & Planned Improvements

The current design keeps the HTTP path thin and moves AI work off the request cycle, which is the right split for media plus model latency. Several gaps are visible in the code and should be treated as follow-up work, not as existing features:

- **Automated tests.** There is no test runner, fixture set, or coverage for auth, meal creation, or the worker.
- **DLQ `maxReceiveCount`.** The redrive policy is `1`, so a single failed receive moves the message to `meals-queue-dlq`. Combined with the worker swallowing analysis errors and writing `status = failed`, many AI failures never reach SQS retry or the DLQ at all. Raising `maxReceiveCount` only helps if the worker rethrows after recording failure, or if failure handling is split between retryable and terminal errors.
- **CI/CD.** The repository has no GitHub Actions (or other) pipeline for typecheck, lint, test, or deploy.
- **Worker timeout vs. queue visibility.** Queue visibility is 60 seconds. Gemini transcription plus analysis can exceed that window; visibility and Lambda timeout should be aligned explicitly.
- **Shared execution role.** HTTP functions, the S3 notifier, and the worker share the provider role. Least privilege can be tightened with per-function roles.
- **Unused dependency.** `openai` can be removed unless a second model provider is actually wired in.
- **Meal read semantics.** `GET /meals/{mealId}` does not return `404` when the meal is absent. List returns only `success` meals, so clients must poll `GET /meals/{mealId}` while status is `uploading` or `processing`.
- **Schema changes.** Without committed migrations, applying `src/db/schema.ts` is an out-of-band Drizzle Kit step.

Front-end: [https://github.com/CarlosAlexandredevv/Foodiary-front](https://github.com/CarlosAlexandredevv/Foodiary-front)
