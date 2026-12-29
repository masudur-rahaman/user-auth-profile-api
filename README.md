# User Authentication & Profile Management API

A Node.js and Express REST API for user authentication and profile management, featuring email/password authentication, Firebase phone authentication, JWT authorization, MongoDB, and Cloudinary image uploads.

## Features

### Authentication
- User registration with email and password
- Email and password login
- Firebase phone authentication using Firebase ID tokens
- JWT access token generation
- Password hashing using bcrypt

### Profile Management
- Retrieve authenticated user profile
- Update name, bio, and location
- Upload and update profile pictures
- Store profile images using Cloudinary
- Attempt to remove previous profile images when replaced

### Validation
- Email format and duplicate email validation
- Phone number format and duplicate phone validation
- Password minimum-length validation
- Structured validation error responses

## Technology Stack

- Node.js
- Express.js 5
- MongoDB and Mongoose
- Firebase Admin SDK
- JSON Web Token (JWT)
- Bcrypt
- Cloudinary
- Multer
- Express Validator
- Dotenv

## Project Structure

```text
.
├── src/
│   ├── config/
│   │   ├── db.js
│   │   ├── firebase.js
│   │   └── multer.js
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   └── profile.controller.js
│   ├── firebase/
│   │   └── serviceAccountKey.json  # Local credential; do not commit
│   ├── middleware/
│   │   └── auth.js
│   ├── models/
│   │   └── User.model.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   └── profile.routes.js
│   ├── utils/
│   └── validation/
├── uploads/
├── server.js
├── package.json
├── package-lock.json
├── .env.example
├── .gitignore
└── README.md
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/user/register` | Register a user |
| POST | `/api/auth/user/login` | Email/password login |
| POST | `/api/auth/user/login-phone` | Firebase phone login |
| GET | `/api/get/profile` | Retrieve authenticated profile |
| PUT | `/api/update/profile` | Update authenticated profile |

## Authentication

Protected profile endpoints require a JWT access token:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Access tokens are configured to expire after one day.

## Registration

**Endpoint:** `POST /api/auth/user/register`

**Content-Type:** `multipart/form-data`

| Field | Required | Description |
|---|---|---|
| name | No | User name |
| email | Yes | Valid, unique email |
| phone | No | Valid, unique phone number |
| password | Yes | Minimum 6 characters |
| bio | No | User biography |
| location | No | User location |
| profilePicture | Yes | JPG or PNG image |

## Email Login

**Endpoint:** `POST /api/auth/user/login`

**Content-Type:** `application/json`

```json
{
  "email": "user@example.com",
  "password": "your_password"
}
```

## Phone Login

**Endpoint:** `POST /api/auth/user/login-phone`

**Content-Type:** `application/json`

```json
{
  "idToken": "FIREBASE_ID_TOKEN"
}
```

The backend verifies the Firebase ID token and retrieves the associated phone number.

## Get Profile

**Endpoint:** `GET /api/get/profile`

Requires a valid JWT access token.

## Update Profile

**Endpoint:** `PUT /api/update/profile`

Requires a valid JWT access token.

Supported fields:
- name
- bio
- location
- profilePicture (optional image upload)

## Image Upload

- Supported MIME types: JPEG and PNG
- Maximum file size: 3 MB
- Local upload handling: Multer
- Remote image storage: Cloudinary

## Environment Configuration

Create a local `.env` file using `.env.example` as a reference.

Required configuration:

```env
PORT=8080
MONGO_URI=
MONGODB_NAME=
JWT_SECRET_KEY=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Firebase Admin credentials must be configured locally at:

`src/firebase/serviceAccountKey.json`

Never commit actual credentials or secrets.

## Installation

```bash
npm install
```

## Run in Development

```bash
npm run dev
```

## Run in Production

```bash
npm start
```

The default port is `8080`.

## Security Considerations

- Keep environment variables private.
- Never publish Firebase service-account credentials.
- Use a strong JWT signing secret.
- Never expose passwords or password hashes in API responses.
- Protect production credentials using environment configuration.

## Development Status

Implemented functionality is documented above.

The following functionality is not currently confirmed as implemented:
- Password reset
- Refresh tokens
- Logout and token revocation
- Email verification
- Automated test suite
- Rate limiting

The current `npm test` script is a placeholder and does not run an automated test suite.

## License

No license has been added yet.
