# ConnectYou

A project for CS19300 Class that connects STEM and Business Majors together to offer a collaborative environment for overlapping skills.

## The Problem

Business and STEM majors have complimentary skills but often struggle to find people of similar interests through colleges. Most students just rely on luck or their friends to find a teammate with similar interest or skill. This project simplifies that search by linking business and STEM majors with overlapping and shared interests, so as to amplify a collaborative environment.

## How It Works

![Architecture System diagram](docs/ConnectYou_CS_193.png)

- [Eisenhower Matrix](docs/Eisenhower_Matrix.pdf)

## Tech Stack

- **Language:** JavaScript, HTML, CSS
- **Libraries:** ReactJs, Tailwind CSS
- **External tools:** Github (git), Firebase (Firestore), GEMMA API.

## Setup

Needed: Node.js 24, Git, npm

```bash
git clone https://github.com/Garvit-M07/ConnectYou.git
cd ConnectYou/connectyou
npm ci
```

### Set up Firebase

1. Create a development project in the [Firebase Console](https://console.firebase.google.com/) and register a **Web app**. Keep a note of the initial details while initializing the project which contain the API key and other useful fields.
2. Under Security, add Authentication and enable SignIn with e-mail and password. Furthermore, add Google as a new provider.
3. Under Databases & Storage, add Firestore to the app.
4. Under the Rules tab in Firestore Database, change the rules to the following:

```bash
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    // profiles: any logged in user can read, you can only write your own
    match /users/{userId} {
      allow read: if request.auth != null;
      allow create, update: if request.auth != null
                            && request.auth.uid == userId;
    }

    // chats: only the two people in the chat can use it
    match /chats/{chatId} {
      allow create: if request.auth != null
                    && request.auth.uid in request.resource.data.users
                    && request.resource.data.users.size() == 2;

      allow read: if request.auth != null
                  && request.auth.uid in resource.data.users;

      // sending a message = update
      // people in the chat can do it, but they can't change who is in the chat
      allow update: if request.auth != null
                    && request.auth.uid in resource.data.users
                    && request.resource.data.users == resource.data.users;
    }
  }
}
```

### Create a `.env.local` in the inner `connectyou` folder, next to `package.json`

```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
VITE_FIREBASE_APP_ID=your_firebase_app_id
VITE_GEMINI_API_KEY=your_gemma_api_key
```

Copy the values from the previous step where you kept a note of these values while creating the application.
Add a separate Gemini key from [Google AI Studio](https://aistudio.google.com/app/apikey).

### Finally run the command:

```bash
npm run dev
```

## Usage

1. Open the folder in an IDE and run the command: `npm run dev`.
2. SignUp/Login depending on your account status.
3. Fill out the questionnare and build your profile.
4. Go to the home page and check for people with similar interests. The user can even view their profiles. If the user wants to connect then there is a chatting feature.
5. Gemma API is connected so the user can ask it to give recommendations.
6. Chat and connect with each other.

## Roadmap

- [x] Login Page
- [x] Signup Page
- [x] Profile View and Edit Page
- [x] Home Page to view all people in general
- [x] Matching page to search people and use AI to help filter people as per requirement
- [x] Chatting Feature to connect with people

## Scheduled Feature

- [x] Gemma API integration for better matchmaking

## Author

Garvit Maheshwari - [github.com/Garvit-M07](https://github.com/Garvit-M07)
