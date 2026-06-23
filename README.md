# React Side Effects Lab

## Overview
This lab demonstrates how to handle **side effects** in React using the `useEffect` hook. The app fetches and displays a random **programming joke** when the page loads and allows users to fetch a new joke with a button click.

## Setup and Installation

1. Clone or fork the repository.
2. Install the required dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
4. Access the application in your browser at `http://localhost:5173`.

## Usage Instructions

- **Automatic Fetching**: When the application first loads, a programming joke is automatically fetched from the Joke API (`https://v2.jokeapi.dev/joke/Programming?type=single`).
- **Loading State**: While the joke is being fetched, a `"Loading..."` message is rendered to keep the user informed.
- **Fetch New Joke**: Click the `"Get a New Joke"` button to trigger a fresh API request, replacing the currently displayed joke with a new one.

## Testing and Verification

To run the automated tests for this project, execute the following command:
```bash
npm run test
```

To run the linter and check for syntax or style issues:
```bash
npm run lint
```
