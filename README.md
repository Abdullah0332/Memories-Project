# Memories-Project

A full-stack app for sharing posts called memories. Each one has a creator, title, message, tags and an image. The React client talks to an Express API that stores the posts in MongoDB.

## Features

- List, create, edit and delete memories
- Like a memory
- Image upload, stored in the database as a base64 string
- Relative timestamps on each card

## Built with

- Client: React (Create React App), Redux with Redux Thunk, Material-UI, Axios, Moment, react-file-base64
- Server: Node.js, Express, Mongoose, dotenv, CORS, nodemon

## Project structure

- `client/src/api/`: HTTP requests
- `client/src/actions/`, `client/src/reducers/`: Redux logic
- `client/src/components/`: form and post cards
- `server/Model/`, `server/controller/`, `server/routes/`: post schema, handlers and routes

## API

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/posts` | List posts |
| POST | `/posts` | Create a post |
| PATCH | `/posts/:id` | Update a post |
| DELETE | `/posts/:id` | Delete a post |
| PATCH | `/posts/:id/likePost` | Add a like |

## Getting started

Server, with a `server/.env` file based on `server/.env.example`:

```bash
cd server
npm install
npm start
```

The client has the API address hardcoded in `client/src/api/index.js`. Change it to the local server, for example `http://localhost:5000/posts` if `PORT` is 5000. Then:

```bash
cd client
npm install
npm start
```

## Environment variables

Set in `server/.env`:

- `PORT`: port for the API
- `MONGO_URI`: MongoDB connection string

## Status and limitations

- Learning project from 2020. It uses older library versions and may need an older Node.js release.
- The Heroku address in the client code no longer responds.
- There is no authentication, so anyone who can reach the API can edit or delete any post.
- The client shows a loading spinner when there are no posts.
