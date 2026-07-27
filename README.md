# Show Birthday

Show Birthday is a small React app that displays a list of people who have birthdays today. Users can remove one person at a time or clear the full list.

## Features

- Displays birthday names, ages, and profile photos
- Shows the current number of birthdays
- Lets users remove individual birthday cards
- Includes clear-all, reset, and empty-state actions

## Getting Started

Install dependencies:

```bash
npm install
```

Start the app:

```bash
npm start
```

Open `http://localhost:3000` in your browser.

## Project Structure

- `src/App.js` renders the main app shell
- `src/Data/Todo.js` manages and displays the birthday list
- `src/Data/data.js` stores the birthday people data
- `src/index.css` contains the shared layout and card styles

## How It Works

The app starts with the birthday data from `src/Data/data.js`. Users can remove one birthday card, clear the full list, or reset the list back to the original data.

## Available Scripts

- `npm start` runs the app locally
- `npm test` starts the test runner
- `npm run test:ci` runs the test suite once for CI or local verification
- `npm run build` creates a production build

## Testing

Run the test suite once with:

```bash
npm run test:ci
```
