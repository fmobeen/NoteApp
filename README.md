# FariaNotes

A browser-based note-taking app with a rich text editor. Notes are saved in the browser's local storage, so no account or server is needed.

## Tech Stack

- React 18 (Create React App)
- React Router 6
- React Quill (rich text editor)
- uuid

## Features

- Create, edit and delete notes, with a confirmation before deleting
- Format note text with the Quill editor
- Set each note's title and date/time
- Browse notes in a collapsible sidebar with a short preview of each
- Open notes by URL (`/notes/:noteId`, `/notes/:noteId/edit`)
- Notes persist across reloads in local storage

## Project Structure

```text
src/
├── index.js      # routes
├── Layout.js     # header, sidebar, note state and storage
├── NoteList.js   # sidebar list
├── NoteItem.js   # sidebar entry
├── WriteBox.js   # note viewer and editor
└── utils.js      # date helper
public/_redirects # single-page app redirect rule
```

## Getting Started

Requires Node.js and npm.

```bash
npm install
npm start
```

The app runs at http://localhost:3000.

To create a production build (the script uses macOS/Linux shell syntax):

```bash
npm run build
```
