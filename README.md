# Mini Message Board

A simple message board application built with Express.js and EJS templating.

## Features

- View all messages on the homepage
- Add new messages via a form
- Messages include username and timestamp
- Clean, responsive design

## Installation

npm install


## Usage

Development mode with auto-restart:
npm run dev

Production mode:
npm start

Visit `http://localhost:3000` in your browser.

## Technologies

- Node.js
- Express.js
- EJS (Embedded JavaScript templating)
- CSS3

## Project Structure

mini-message-board/
├── app.js # Main application file
├── routes/
│ └── index.js # Route handlers
├── views/
│ ├── index.ejs # Homepage template
│ └── form.ejs # New message form template
└── public/ # Static assets