# Chat App

A chat application with a React front end and an Express and MongoDB API.

## Features

- Sign up, log in and stay signed in with JSON Web Tokens
- Edit your profile, with the picture stored in Cloudinary
- API for listing the people you have talked to, with their messages

## Stack

- **Client:** React 19, Vite, React Router, Tailwind CSS 4
- **Server:** Express 5, Mongoose, Socket.IO, Cloudinary

## Run it locally

You need Node.js 24 (see `.nvmrc`) and a MongoDB database.

```bash
git clone https://github.com/Ashutosh-Neupane/Chatapp.git
cd Chatapp

# API
cd server
npm install
cp .env.example .env      # then fill in the values
npm start

# Web app, in a second terminal
cd client
npm install
npm run dev
```

The web app runs on <http://localhost:5173> and the API on port 5000 unless `PORT` is set.

### Environment variables

| Where | Name | Purpose |
|---|---|---|
| `server/.env` | `MONGODB_URI` | MongoDB connection string |
| `server/.env` | `JWT_SECRET` | Long random string used to sign tokens |
| `server/.env` | `CLOUDINARY_NAME` | Cloudinary cloud name |
| `server/.env` | `CLOUDINARY_API_KEY` | Cloudinary API key |
| `server/.env` | `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `server/.env` | `PORT` | API port, 5000 by default |

## API

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/signup` | Create an account |
| POST | `/api/login` | Log in |
| GET | `/api/checkauth` | Current user (signed in) |
| PUT | `/api/updateProfile` | Update the profile (signed in) |
| GET | `/api/conversation-users/conversations/all` | People you have talked to (signed in) |
| GET | `/api/status` | Health check |

## Status

The client screens are not connected to the API yet, and Socket.IO is installed but has no live messaging code.
