# EduConnect

EduConnect is an Edunet edtech project for exploring and delivering online courses. It combines a React client with a Node.js/Express API and MongoDB.

## Features

Browse course categories and details, manage accounts and profiles, organize course sections and subsections, track progress, rate and review courses, and use the payment integration.

## Tech stack

React, Redux, React Router and Tailwind CSS on the client; Node.js, Express, MongoDB and Mongoose on the server. Cloudinary, Razorpay and Nodemailer support media, payments and email.

## Repository layout

public/ contains static assets. src/ contains the React app, including components, pages, state, services and assets. server/ contains the API, configuration, controllers, middleware, models, routes, mail templates and utilities.

## Local setup

Install Node.js and npm, and provide a MongoDB connection. From the repository root run npm install; then run cd server, npm install, and return to the root.

Copy server/.env.example to server/.env and fill in JWT_SECRET, MONGODB_URL, MAIL_HOST, MAIL_USER and MAIL_PASS. Check server/config and the payment code for additional Cloudinary and Razorpay settings.

In a root .env, set REACT_APP_BASE_URL to the server API base, for example http://localhost:4000/api/v1. The client endpoints are defined in src/services/apis.js.

From the repository root, run npm run dev to start both client and server. The server defaults to port 4000. To run them separately, use npm start and npm run server in another terminal.

## Other scripts

From the root, npm run build builds the client and npm test runs its test script. In server/, npm start runs the API and npm run dev runs it with nodemon.

## Screenshot

![EduConnect](screenshots/EduConnect-live.png)
