<div align="center">

# LiveChat

**A real-time one-to-one chatroom** built with Socket.IO, React, Express & MongoDB.

<img src="https://img.shields.io/badge/-React-black?style=for-the-badge&logo=react&logoColor=white&color=61DAFB" alt="react" />
<img src="https://img.shields.io/badge/-Node.js-black?style=for-the-badge&logo=node.js&logoColor=white&color=339933" alt="nodejs" />
<img src="https://img.shields.io/badge/-Express-black?style=for-the-badge&logo=express&logoColor=white&color=000000" alt="express" />
<img src="https://img.shields.io/badge/-Socket.IO-black?style=for-the-badge&logo=socket.io&logoColor=white&color=010101" alt="socketio" />
<img src="https://img.shields.io/badge/-MongoDB-black?style=for-the-badge&logo=mongodb&logoColor=white&color=47A248" alt="mongodb" />
<img src="https://img.shields.io/badge/-Webpack-black?style=for-the-badge&logo=webpack&logoColor=white&color=8DD6F9" alt="webpack" />

<img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="license" />
<img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge" alt="prs" />

<br />

<a href="https://github.com/WebDev-Ayush">
  <img src="https://img.shields.io/badge/-Ayush%20Bisht-black?style=for-the-badge&logo=github&logoColor=white&color=181717" alt="author" />
</a>

</div>

## Overview

LiveChat is a full-stack, real-time chat application. A user signs up with a **unique
username**, sees every other registered user as a "contact", and exchanges messages
instantly over WebSockets (Socket.IO). Every message is persisted in MongoDB, and unread
messages surface as notification badges on the contact list.

## Architecture

```
LiveChat/
├── public/                  # Static pages, bundled JS and assets
│   ├── outputs/             # Webpack build output (login.js, signup.js, chatroom.js)
│   ├── assets/              # Images, default avatar, favicon
│   ├── login.html
│   ├── signup.html
│   └── chatroom.html
├── src/
│   ├── app/                 # React front-end components
│   ├── models/              # Mongoose schemas (User, Message)
│   └── socket/              # Socket + DB logic (UserSocket, MessageSocket)
├── server.js                # Express + Socket.IO server, REST endpoints
├── webpack.config.js
└── package.json
```

## Tech Stack

| Layer        | Technology                                                          |
| ------------ | ------------------------------------------------------------------- |
| **Front-end**| React 16, @material-ui/core, @livechat/ui-kit, axios, socket.io-client |
| **Back-end** | Node.js, Express, Socket.IO                                         |
| **Database** | MongoDB, Mongoose, mongoose-unique-validator                        |
| **Build**    | Webpack 4, Babel 7                                                  |

## Features

- **Sign up / log in** with a username + password (username is enforced unique)
- **Contact list** — every registered user, with the friend you're chatting with highlighted
- **One-to-one real-time messaging** over Socket.IO
- Messages sorted by timestamp, newest at the bottom
- Your own messages on the **right**, your friend's on the **left** (name + time shown)
- **Unread-message notification badges** with a count
- Built-in emoji, Enter-to-send, and an empty-message guard
- **Responsive design** — works on iPhone / Android
- Logout

## Getting Started

### Prerequisites

- **Node.js** >= 16
- **MongoDB** — tested against MongoDB 8.0

> **Important — use `mongoose@^5.13.23`.**
> Older `mongoose@5.1.x` bundles a legacy driver (`OP_QUERY`) that **cannot talk to
> MongoDB 6.0+**. On a modern MongoDB it silently breaks the uniqueness check and every
> signup fails with `User validation failed`. The current `package.json` already pins a
> working version.

### Installation

```bash
npm install
```

### Build the front-end bundles

```bash
npm run build
```

### Run the server

```bash
node server.js
```

The app is served on **http://localhost:3000** by default. To use a different port:

```bash
PORT=4000 node server.js
```

> `npm start` runs the server with `nodemon` (auto-reload), but `nodemon` must be
> installed globally first: `npm install -g nodemon`.

### Open the app

- Login — [http://localhost:3000/login](http://localhost:3000/login)
- Sign up — [http://localhost:3000/signup](http://localhost:3000/signup)
- Chatroom — [http://localhost:3000/chatroom](http://localhost:3000/chatroom)

## API Reference

| Method | Endpoint            | Description                              |
| ------ | ------------------- | ---------------------------------------- |
| POST   | `/user/signup`      | Register a new user                      |
| POST   | `/user/login`       | Authenticate an existing user            |
| GET    | `/user/myicon`      | Fetch a user's avatar                    |
| GET    | `/user/allusers`    | Load the contact list for a user         |
| GET    | `/msg/both`         | Load the message history between two users |

**Socket.IO events:** `username` (register a socket to a user), `message` (send/receive a
message), `disconnect` (unregister the socket).

## Database

- **Database:** `messagedb` (MongoDB)
- **Collections:** `users`, `messages`

#### UserSchema

```javascript
const userSchema = mongoose.Schema({
  username: { type: String, required: true, unique: true }, // "ayush"
  password: { type: String, required: true },               // plaintext (see Known Issues)
  icon: { type: String, required: true },                   // './assets/default.png'
  updateTime: Date                                          // ISODate("2026-12-16T00:17:39Z")
});
userSchema.plugin(uniqueValidator); // rejects duplicate usernames
```

#### MessageSchema

```javascript
const messageSchema = mongoose.Schema({
  from: String,      // "ayush"
  to: String,        // "rohan"
  msg: String,       // "How is your mid-term exam?"
  time: String,      // "20:23:27"
  timestamp: String  // "1526819007387"
});
```

## Screenshots

1. Login — [http://localhost:3000/login](http://localhost:3000/login)

![login](./img/login.png)

2. Sign Up — [http://localhost:3000/signup](http://localhost:3000/signup)

![signup](./img/signup.png)

3. Chatroom — [http://localhost:3000/chatroom](http://localhost:3000/chatroom)

![chat](./img/chat1.png)

4. Receiving messages

![chat](./img/chat2.png)

5. Responsive design (iPhone 6/7 & Android)

| mobile_1.png            | mobile_2.png            |
| ----------------------- | ----------------------- |
| ![](./img/mobile_1.png) | ![](./img/mobile_2.png) |

## Known Issues

1. `npm run build` prints some Webpack size warnings — they are harmless and can be ignored.

   ![build](./img/build.png)

2. **[IMPORTANT]** Passwords are stored in **plaintext** and are not encrypted. Never
   reuse a real password here.

   ![encrypt](./img/encrypt.png)

## Roadmap

- [ ] Upload images and videos
- [ ] Upload custom user avatars
- [ ] Delete messages
- [ ] Chatbot
- [ ] Message search
- [ ] "User is typing…" indicator
- [ ] Facebook / GitHub login

## Contributing

Contributions are welcome! Open an issue or submit a pull request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## Author

**Ayush Bisht** — [@WebDev-Ayush](https://github.com/WebDev-Ayush)
