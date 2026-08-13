# EitaaBun

An **MTProto client** for [Eitaa Messenger](https://eitaa.com) — one of the most popular messaging apps in Iran.

This project exposes a local **Express HTTP API** (default port `1234`) that wraps MTProto operations and provides **more than 30 web services**, covering:

- Authentication (send code, login, 2FA / password, session management)
- Contacts
- Groups & channels
- Messaging (text, media, forward, edit, delete, pin, read)
- Profile management
- File upload / download

Built with **Bun** + TypeScript + Express.

---

## Features

- Phone-based authentication flow
- Contact management (add / delete / list)
- Full group & channel operations (create, permissions, members, admins, join links…)
- Send text messages and media
- Forward, edit, delete, pin messages
- Read dialogs and download files
- Profile updates, username, privacy settings, sessions
- Local session storage

---

## Requirements

- [Bun](https://bun.sh) (tested with ~1.1.x)

---

## Installation

```bash
git clone https://github.com/ghaemifard/EitaaBun.git
cd EitaaBun
bun install
```

---

## Running the Server

```bash
bun run index.ts
```

The server starts at:

```
http://localhost:1234
```

- `GET /` → returns `Eitaa Manager`
- All API routes are prefixed with `/eitaa/`

---

## Authentication

Most endpoints require a prior successful login. Sessions are associated with the phone number.

### 1. Send Code

```http
POST /eitaa/auth/sendCode
Content-Type: application/json

{
  "phone": "+989171020000"
}
```

**Example response:**

```json
{
  "imei": "xqgotffw930yy5p__web",
  "phone_hash": "b38eea32636fde99472ab3dc789f0000",
  "next": "auth.codeTypeCall"
}
```

### 2. Login

```http
POST /eitaa/auth/login
Content-Type: application/json

{
  "phone": "+989171020000",
  "code": "88451"
}
```

**Example response:**

```json
{
  "token": "666ea872094f28.18214519_54052899",
  "imei": "kqebamoz430rq8c__web",
  "user_id": "54052899",
  "access_hash": "947710453"
}
```

### Other Auth Endpoints

| Method | Endpoint                   | Description               |
| ------ | -------------------------- | ------------------------- |
| POST   | `/eitaa/auth/logout`       | Logout                    |
| POST   | `/eitaa/auth/loadSession`  | Load existing session     |
| POST   | `/eitaa/auth/makeTwoSteps` | Enable / enforce 2FA      |
| POST   | `/eitaa/auth/loginByPass`  | Login with password (2FA) |

---

## Groups

### Create Group

```http
POST /eitaa/groups/create
Content-Type: application/json

{
  "phone": "+989171020000",
  "title": "My Group Title",
  "ids": [34000667]
}
```

**Response:**

```json
{
  "groupId": "55563703",
  "channelId": "55563704",
  "access_hash": "-709360817"
}
```

### Change Group Picture

```http
POST /eitaa/groups/changePicture
{
  "phone": "+989171020000",
  "path": "/path/to/image.jpeg",
  "id": 55005711
}
```

**Response:**

```json
{
  "result": "ok"
}
```

### Change Permissions

```http
POST /eitaa/groups/changePermissions
{
  "phone": "+989171020000",
  "id": 55005711,
  "canSendMessages": true,
  "canSendMedia": true,
  "canForwardMessages": true,
  "canSendGifs": false,
  "canSendLinks": false,
  "canAddMembers": false,
  "canViewMembers": false
}
```

### Add Member

```http
POST /eitaa/groups/addMember
{
  "phone": "+989171020000",
  "id": 55005711,
  "uid": 6544905,
  "access_hash": 2130736112
}
```

**Response:**

```json
{
  "success": "ok"
}
```

### Other Group Endpoints

| Method | Endpoint                                | Description                        |
| ------ | --------------------------------------- | ---------------------------------- |
| POST   | `/eitaa/groups/change`                  | Change group title / info          |
| POST   | `/eitaa/groups/leave`                   | Leave group                        |
| POST   | `/eitaa/groups/addAdmin`                | Add admin                          |
| POST   | `/eitaa/groups/editAdmin`               | Edit admin privileges              |
| POST   | `/eitaa/groups/changeMemberPermissions` | Change specific member permissions |
| POST   | `/eitaa/groups/getMembers`              | List members                       |
| POST   | `/eitaa/groups/getAdmins`               | List admins                        |
| POST   | `/eitaa/groups/delete`                  | Delete group                       |
| POST   | `/eitaa/groups/deleteMember`            | Remove member                      |
| POST   | `/eitaa/groups/getLink`                 | Get join / invite link             |

---

## Contacts

### Add Contact

```http
POST /eitaa/contacts/add
{
  "phone": "+989171020000",
  "peerPhone": "+989171021111",
  "firstname": "mohammad"
}
```

**Response:**

```json
{
  "id": "6541000",
  "acces_hash": "2160706000",
  "status": "userStatusLastWeek"
}
```

### Other Contact Endpoints

| Method | Endpoint                        | Description       |
| ------ | ------------------------------- | ----------------- |
| POST   | `/eitaa/contacts/delete`        | Delete contact    |
| GET    | `/eitaa/contacts/getAll/:phone` | List all contacts |

---

## Messages

### Send Text Message

```http
POST /eitaa/messages/send
{
  "phone": "+989171020000",
  "message": "This is a test message",
  "id": 54735000,
  "access_hash": 0,
  "type": "group",
  "replyTo": 0
}
```

**Response:**

```json
{
  "result": "ok"
}
```

### Send Media

```http
POST /eitaa/messages/sendMedia
{
  "phone": "+989171020000",
  "id": 54735000,
  "path": "/path/to/file.jpeg",
  "access_hash": 0,
  "message": "Hey man",
  "type": "group",
  "media_type": "file"
}
```

### Read Messages

```http
POST /eitaa/messages/read
{
  "phone": "+989171020000",
  "id": 54735000,
  "access_hash": 0,
  "offset": 0,
  "size": 2,
  "downward": false,
  "type": "group"
}
```

### Other Message Endpoints

| Method | Endpoint                  | Description     |
| ------ | ------------------------- | --------------- |
| POST   | `/eitaa/messages/forward` | Forward message |
| POST   | `/eitaa/messages/delete`  | Delete message  |
| POST   | `/eitaa/messages/edit`    | Edit message    |
| POST   | `/eitaa/messages/pin`     | Pin message     |
| POST   | `/eitaa/messages/mark`    | Mark as read    |
| POST   | `/eitaa/messages/dialogs` | Get dialogs     |
| POST   | `/eitaa/messages/getFile` | Download file   |

---

## Profile

All under `/eitaa/profile/`:

| Method | Endpoint           | Description                    |
| ------ | ------------------ | ------------------------------ |
| POST   | `/change`          | Update profile info            |
| POST   | `/changePicture`   | Change profile picture         |
| POST   | `/getSessions`     | List active sessions           |
| POST   | `/restrictPrivacy` | Restrict who can add to groups |
| POST   | `/setUsername`     | Set username                   |
| POST   | `/checkUsername`   | Check username availability    |
| POST   | `/getPictureInfo`  | Get profile picture metadata   |
| POST   | `/getPicture`      | Download profile picture       |
| POST   | `/startUpdates`    | Start receiving updates        |
| POST   | `/stopUpdates`     | Stop receiving updates         |

---

## Important Notes

- Almost every request requires the `phone` field of the logged-in account.
- Peer `type` is usually `"group"`, `"channel"`, or user-related.
- Many operations require a valid `access_hash` (returned by previous calls).
- Media uploads expect a local filesystem `path`.
- Sessions and temporary files are stored under the path defined in `utils.ts` (`savePath`).
- This is an **unofficial** client. Use it responsibly and in accordance with Eitaa’s terms of service and applicable laws.

---

## Project Structure

```
├── index.ts                 # Entry point (starts Express server)
├── src/
│   ├── MainExpress.ts       # Express app + route mounting
│   ├── web/                 # Controllers & Routes
│   │   ├── AuthController.ts / AuthRoutes.ts
│   │   ├── GroupController.ts / GroupRoutes.ts
│   │   ├── ContactController.ts / ContactRoutes.ts
│   │   ├── MessageController.ts / MessageRoutes.ts
│   │   ├── ProfileController.ts / ProfileRoutes.ts
│   │   └── ...
│   ├── mtproto/             # Low-level MTProto implementation
│   │   ├── connection.js
│   │   ├── tl_utils.js
│   │   ├── bin_utils.js
│   │   └── ...
│   └── utils.ts
├── package.json
└── tsconfig.json
```

---

## Disclaimer

This project is provided **as-is** for educational and interoperability purposes.  
It is **not affiliated** with Eitaa or its developers.
