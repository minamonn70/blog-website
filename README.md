# MeanCourse Blog

MeanCourse is a MEAN-stack blog application with Angular on the frontend and Node.js, Express, MongoDB, and Mongoose on the backend.

Features include:
- User signup and login
- JWT authentication
- Creating, editing, listing, and deleting posts
- Image uploads
- Pagination

## Prerequisites

- Node.js and npm
- MongoDB Atlas, or another MongoDB connection available to the backend
- Angular CLI is installed locally with the project dependencies

## Install dependencies

Run the following in the repository root:

```powershell
npm install
```

The backend has a separate dependency manifest:

```powershell
cd backend
npm install
cd ..
```

## Configure the backend

Set these environment variables before starting the backend.

| Variable | Purpose |
| --- | --- |
| `MONGO_ATLAS_PW` | Password for the MongoDB Atlas user configured in `backend/app.js` |
| `JWT_KEY` | Secret key used to sign and verify JWT authentication tokens |
| `PORT` | Optional backend port; defaults to `3000` |

In PowerShell:

```powershell
$env:MONGO_ATLAS_PW="your-mongodb-password"
$env:JWT_KEY="a-long-random-secret"
```

The variables must be set in the same terminal used to start the backend.

For a persistent local setup, create a private environment file such as `.env`, but do not commit it. This project does not currently load `.env` files automatically, so set variables in the terminal or process manager.

Generate a strong JWT secret, for example:

```powershell
[Convert]::ToHexString([Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
```

## Run the application

Start the backend in one terminal:

```powershell
npm run start:server
```

The backend runs at `http://localhost:3000` by default.

Start the Angular frontend in a second terminal:

```powershell
npm start
```

Open `http://localhost:4200`. The frontend development API URL is `http://localhost:3000/api`.

## Build for production

Build the Angular application:

```powershell
npm run build -- --configuration production
```

Generated files are written to `dist/mean-course`.

Update `apiUrl` in `src/environments/environment.prod.ts` to the URL of your deployed backend API before building for deployment.

## Tests

Run unit tests:

```powershell
npm test
```

Run end-to-end tests:

```powershell
npm run e2e
```

End-to-end tests require the Angular development server and appropriate browser setup.

## Security review

- No real MongoDB password or JWT signing key is stored directly in the source files.
- MongoDB credentials are read from `MONGO_ATLAS_PW`; the JWT key is read from `JWT_KEY`.
- The MongoDB Atlas URI contains a username and cluster hostname, neither of which is a password, but both are tied to the existing database configuration.
- Keep database passwords and JWT keys out of source control and rotate them if they may have been exposed.
- `.env` files and common private key formats should not be committed.
