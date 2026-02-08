# Habit Tracker

Habit Tracker is a React Native (Expo) app for building and maintaining habits. It supports authentication, habit creation, and tracking streaks over time.

## Features

- Create, edit, and delete habits - deletion via swipe right.
- Track daily completions - completion via swipe left.
- View streaks and historical progress.
- Appwrite-based authentication and data storage.

## Tech Stack

- Expo + React Native
- Expo Router for navigation
- Appwrite for auth and database
- React Native Paper for UI
- TypeScript

## Screenshots

## 📱 App Screenshots

| Login                                | Add Habit                                | Today's Habits                               | Streaks                                |
| ------------------------------------ | ---------------------------------------- | -------------------------------------------- | -------------------------------------- |
| ![Screen 1](assets/images/login.jpg) | ![Screen 1](assets/images/add_habit.jpg) | ![Screen 1](assets/images/todays_habits.jpg) | ![Screen 1](assets/images/streaks.jpg) |

## Project Structure

```
app/                App routes (Expo Router)
  _layout.tsx       Root layout and auth guard
  auth.tsx          Auth screen
  (tabs)/           Tab screens
    index.tsx       Today habits
    add-habit.tsx   Create habit
    streaks.tsx     Streaks view
lib/                Appwrite and auth context
types/              Shared TypeScript types
assets/             App icons/images
```

## Prerequisites

- Node.js (LTS recommended)
- npm (bundled with Node.js)
- Expo Go or a device/emulator for running the app

## Environment Variables

Create a .env.local file in the project root with your Appwrite configuration.

Use .env.example as a template:

```bash
cp .env.example .env.local
```

Then fill in your actual values:

```
EXPO_PUBLIC_APPWRITE_PROJECT_ID="your-project-id"
EXPO_PUBLIC_APPWRITE_PROJECT_NAME="your-project-name"
EXPO_PUBLIC_APPWRITE_ENDPOINT="https://cloud.appwrite.io/v1"
EXPO_PUBLIC_APPWRITE_PLATFORM="com.yourcompany.habittracker"
EXPO_PUBLIC_DB_ID="your-database-id"
EXPO_PUBLIC_HABITS_COLLECTION_ID="your-habits-collection-id"
EXPO_PUBLIC_COMPLETIONS_COLLECTION_ID="your-completions-collection-id"
```

**Important:**

- All variables must be prefixed with `EXPO_PUBLIC_` to be accessible in your code.
- Use the `!` operator (non-null assertion) when accessing env vars in TypeScript.
- Never commit .env.local to source control.

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the project directory:

```bash
cd habit-tracker
```

3. Install dependencies:

```bash
npm install
```

## Running the App

Start the Expo dev server:

```bash
npm start
# or
npx expo start
```

### Platform-Specific Launch

Run directly on a specific platform:

```bash
npm run android    # Launch on Android emulator/device
npm run ios        # Launch on iOS simulator/device
npm run web        # Launch in web browser
```

### Connection Options

Choose one of the following:

- Press `a` for Android emulator.
- Press `i` for iOS simulator.
- Press `w` for web browser.
- Scan the QR code with Expo Go on your phone.

## Available Scripts

| Script                    | Description                          |
| ------------------------- | ------------------------------------ |
| `npm start`               | Start Expo dev server                |
| `npm run android`         | Launch on Android                    |
| `npm run ios`             | Launch on iOS                        |
| `npm run web`             | Launch in browser                    |
| `npm run lint`            | Run ESLint (quiet)                   |
| `npm run lint:fix`        | Auto-fix linting issues              |
| `npm run format`          | Format code with Prettier            |
| `npm run format:check`    | Check code formatting                |
| `npm run typecheck`       | Run TypeScript compiler checks       |
| `npm run typecheck:watch` | Watch mode for type checking         |
| `npm run validate`        | Run lint + typecheck + format checks |
| `npm run reset-project`   | Reset to blank project state         |

**Pre-commit Hooks:**

- Husky runs lint-staged on commit to auto-format staged files.

## Appwrite Setup

This app uses Appwrite for authentication and database. You'll need to set up:

### 1. Create Appwrite Project

- Sign up at [Appwrite Cloud](https://cloud.appwrite.io) or self-host.
- Create a new project and note the Project ID.

### 2. Create Database & Collections

**Database:** Create a database and note its ID.

**Habits Collection:**

- Attributes:
  - `user_id` (string, required)
  - `title` (string, required)
  - `description` (string, required)
  - `frequency` (string, required)
  - `streak_count` (integer, default: 0)
  - `last_completed` (string, required)
- Permissions: Document-level (users can CRUD their own habits)

**Completions Collection:**

- Attributes:
  - `habit_id` (string, required)
  - `user_id` (string, required)
  - `completed_at` (string, required)
- Permissions: Document-level (users can create and read their own completions)

### 3. Configure .env.local

Add your Appwrite IDs to .env.local as described in the Environment Variables section.

## Containerization (Docker)

This repo includes a Docker setup for running the Expo dev server in a container.

### Prerequisites

- Docker Desktop (or Docker Engine + Compose plugin).
- A valid .env.local file.

### Run with Docker Compose

```bash
docker compose up --build
```

This will:

- Build the image from Dockerfile.
- Start the Expo dev server inside the container.
- Bind port 8081 to your host.

To stop the container:

```bash
docker compose down
```

**Notes:**

- The container runs Expo in localhost mode.
- Your source code is mounted, so changes reflect immediately.
- If you change dependencies in package.json, rebuild with `--build`.
- The container reads .env.local for Appwrite configuration.

## Troubleshooting

**Expo Connection Issues:**

- Ensure your device is on the same network as your dev machine.
- In Expo dev tools, try tunnel mode if LAN doesn't work.
- For iOS simulator, ensure Xcode Command Line Tools are installed.

**Docker Issues:**

- Confirm port 8081 is not in use: `netstat -an | findstr 8081` (Windows) or `lsof -i :8081` (Mac/Linux).
- If container fails to start, check logs: `docker compose logs`.

**Appwrite Connection Failures:**

- Verify .env.local has correct Appwrite endpoint and IDs.
- Check that collections have proper read/write permissions.
- Ensure platform identifier matches your Appwrite project settings.

**TypeScript Errors:**

- Run `npm run typecheck` to see all type errors.
- Ensure you're using the `!` operator for env variables: `process.env.EXPO_PUBLIC_DB_ID!`

**Build Failures:**

- Clear Expo cache: `npx expo start -c`.
- Delete node_modules and reinstall: `rm -rf node_modules && npm install`.

## Code Quality

- **Linting:** ESLint with Expo config + Prettier integration.
- **Formatting:** Prettier with tabs, single quotes, 100-char width.
- **Type Safety:** Strict TypeScript with path aliases (`@/*`).
- **Git Hooks:** Pre-commit formatting via Husky + lint-staged.

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Make your changes with clear commit messages.
4. Run `npm run validate` before committing.
5. Push and open a Pull Request.

## License

See [LICENSE](LICENSE) file for details.
