# Team 15 Study App

Team 15 Study App is a study organizer for keeping track of what you worked on and planning what to study next. It pairs a configurable countdown timer with session notes and a calendar, with a React web app and a Flutter mobile client backed by the same API.

## Features

- Run a timed study session with an audible alarm and save session notes.
- Browse notes by date in the calendar. On the web, schedule notes for a future date and time, and edit or delete calendar entries.
- Create an account, verify your email, sign in, and request a password reset.

## Repository layout

| Location | Role |
| --- | --- |
| [`frontend/`](frontend/) | React, TypeScript, and Vite web app |
| [`server.js`](server.js), [`api.js`](api.js) | Node.js and Express API with MongoDB storage and JWT-based sessions |
| [`sendMail.js`](sendMail.js) | Resend email delivery for verification and password resets |
| [`mobile/`](mobile/) | Flutter client for study sessions and calendar notes |
| [`tests/`](tests/) | Jest and Supertest tests for API routes and JWT helpers |

## Run the web app locally

Use Node.js 22.18 or a later 22.x release, npm, a MongoDB connection, and a Resend API key. The API uses the `COP4331Cards` database. Set these variables in the shell that starts the backend. The deployed server also reads `/var/cardsServer/.env`.

| Environment variable | Local configuration |
| --- | --- |
| `MONGODB_URI` | Connection URI for your MongoDB instance |
| `ACCESS_TOKEN_SECRET` | A secret value used to sign access tokens |
| `RESEND_API_KEY` | API key for sending verification and reset emails |
| `FROM_EMAIL` | Sender address authorized by your Resend account. The default is `onboarding@resend.dev`. |
| `APP_URL` | `http://localhost:5173` for links in verification and reset emails |

From the repository root, install and start the API on port 5000.

```sh
npm ci
npm start
```

In a second terminal, start the web client, then open `http://localhost:5173`.

```sh
cd frontend
npm ci
npm run dev
```

## Run the mobile app

Use a Flutter SDK that includes Dart 3.11.4 or a later Dart 3.x release. Start an emulator or connect a device, then run the following commands from the repository root. The mobile client uses `https://team15study.com` as its API host by default.

```sh
cd mobile
flutter pub get
flutter run
```

## Tests and build

From the repository root, run `npm test -- --runInBand` after installing dependencies. The API tests mock email delivery and write temporary users and notes to MongoDB. Set `MONGODB_URI` to a development MongoDB instance and provide `ACCESS_TOKEN_SECRET` before running the suite.

From `frontend/`, run `npm run build` to type-check and build the web app into `dist/`.

## Deployment

The [GitHub Actions workflow](.github/workflows/deploy.yml) builds the web client on pushes to `main`, copies the web build and API files to the server, and reloads Express through PM2 and Nginx.
