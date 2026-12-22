# MERNCAMP server

The REST API and real-time server behind MERNCAMP, a social network for developers. It is built with Express 5, MongoDB, and Socket.IO, and it pairs with the [merncamp-client](https://github.com/alijamshidy/merncamp-client) Next.js frontend.

## Features

- Registration and login with bcrypt-hashed passwords (12 salt rounds) and JWTs that expire after 7 days
- Password reset with a secret answer chosen at registration
- Profile updates for name, username, about text, password, secret, and image
- Follow, unfollow, user search, and a people-to-follow list
- Posts with text, an optional image, likes, and comments
- A paginated news feed with three posts per page, limited to the users you follow and your own posts
- Image uploads to Cloudinary with a 5 MB limit
- Post ownership checks and an admin role that can delete any post
- A Socket.IO `new-post` event that pushes new posts to connected clients

## Tech stack

- [Node.js](https://nodejs.org/), [Express 5](https://expressjs.com/), and [Mongoose 8](https://mongoosejs.com/)
- JWT with `jsonwebtoken` and `express-jwt`
- [bcrypt](https://github.com/kelektiv/node.bcrypt.js) for password hashing
- [Socket.IO 4](https://socket.io/) for real-time events
- [Cloudinary](https://cloudinary.com/) and `express-formidable` for image uploads
- `nanoid` for generated usernames, `morgan` for logging, and `cors`

## Getting started

You need Node.js 18 or later and a MongoDB instance, either local or on [MongoDB Atlas](https://www.mongodb.com/atlas).

```bash
git clone https://github.com/alijamshidy/merncamp-server.git
cd merncamp-server
npm install
cp .env.example .env
npm start
```

The server listens on the port from `PORT`, `8000` in the example file. `npm start` runs `nodemon server.js`, so the server restarts when files change.

### Environment variables

| Variable | Description |
| --- | --- |
| `PORT` | Port the server listens on |
| `DB_URL` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign and verify tokens |
| `CLOUDINARY_NAME` | Cloudinary cloud name |
| `CLOUDINARY_KEY` | Cloudinary API key |
| `CLOUDINARY_SECRET` | Cloudinary API secret |
| `CLIENT_URL` | Frontend origin for CORS and Socket.IO, for example `http://localhost:3000` |

> [!IMPORTANT]
> `CLIENT_URL` is the only allowed origin. Requests from other origins fail CORS checks.

## Authentication

`POST /api/login` returns a `token` and the user object. Send the token on protected routes in the `Authorization` header:

```text
Authorization: Bearer <token>
```

New users receive the `Subscriber` role. To create an admin, set `role` to `Admin` on the user document in MongoDB.

## API reference

All routes live under `/api`. Routes marked Auth need a valid token, and Admin routes also need the `Admin` role.

### Users

| Method | Route | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/register` | Public | Create an account with `name`, `email`, `password`, and `secret` |
| `POST` | `/login` | Public | Return a token and the user |
| `POST` | `/forgot-password` | Public | Reset a password with `email`, `newPassword`, and `secret` |
| `GET` | `/current-user` | Auth | Check that the token belongs to an existing user |
| `GET` | `/current-admin` | Admin | Check that the user is an admin |
| `PUT` | `/profile-update` | Auth | Update the current user's profile |
| `GET` | `/find-people` | Auth | List up to 10 users you do not follow |
| `GET` | `/user-following` | Auth | List the users you follow |
| `PUT` | `/user-follow` | Auth | Follow the user in `_id` |
| `PUT` | `/user-unfollow` | Auth | Unfollow the user in `_id` |
| `GET` | `/search-user/:query` | Public | Search users by name or username |
| `GET` | `/user/:username` | Public | Get a user by username |

### Posts

| Method | Route | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/create-post` | Auth | Create a post with `content` and an optional `image` |
| `POST` | `/upload-image` | Auth | Upload an `image` file to Cloudinary |
| `GET` | `/get-posts` | Auth | Get the 10 latest posts |
| `GET` | `/news-feed/:page` | Auth | Get one page of the news feed |
| `GET` | `/user-post/:_id` | Auth | Get one post with its comments |
| `PUT` | `/update-post/:_id` | Owner | Update a post |
| `DELETE` | `/delete-post/:_id` | Owner | Delete a post and its image |
| `PUT` | `/like-post` | Auth | Like the post in `_id` |
| `PUT` | `/unlike-post` | Auth | Remove a like |
| `PUT` | `/add-comment` | Auth | Add a comment with `postId` and `comment` |
| `PUT` | `/remove-comment` | Auth | Remove a comment |
| `GET` | `/total-post-count` | Public | Count all posts |
| `GET` | `/posts` | Public | List all posts, newest first |
| `GET` | `/post/:_id` | Public | Get one post with its comments |
| `DELETE` | `/admin/delete-post/:_id` | Admin | Delete any post |

### Socket.IO

| Event | Direction | Description |
| --- | --- | --- |
| `new-post` | Client to server | A client announces a new post |
| `new-post` | Server to other clients | The server broadcasts the post to every other connected client |

## Data models

- `User` in the `User` collection: `name`, `email`, `password`, `secret`, `username`, `about`, `image`, `role`, `following`, and `followers`
- `posts`: `content`, `postedBy`, `image`, `likes`, and `comments`, each with `text`, `created`, and `postedBy`

## Project structure

```text
server.js       Express app, Socket.IO setup, and route auto-loading
routes/         one file per route group, loaded from the folder at startup
controllers/    request handlers
middlewares/    JWT check, post ownership check, and admin check
models/         Mongoose schemas
helpers/        password hashing
utils/          MongoDB connection
```

Every file in `routes/` mounts under `/api` automatically, so a new route file needs no registration.
