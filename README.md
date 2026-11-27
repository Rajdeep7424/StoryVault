# StoryVault

A reading platform for short stories and serials, built with React and Firestore.

**Live:** [Storyvault](https://test-storyvault.netlify.app/)

---

## What it is

StoryVault is a library of stories across genres. The home page surfaces the four most recent additions, the collection page lists everything, and each story has its own page with the full text and genre tags.

Stories live in Firestore rather than in the repository, so adding one is a data change rather than a code change — which was the entire point of rebuilding it.

---

## Why it was rebuilt

I built this site twice. The first version was plain HTML, CSS and JavaScript — 66 hand-written pages, with a script injecting the navbar into each one so it wasn't duplicated 66 times, and a folder of templates I copied by hand for every new story.

That worked, and it taught me exactly why frameworks exist: the moment a project needs hand-rolled components and a hand-rolled template system, you should use something that already does both.

This version replaced the injected navbar with a router, the copied templates with components, and the manual page list with a Firestore collection. Adding a story went from editing HTML to writing a document.

The original is still public: [StoryVault-html-css](https://github.com/Rajdeep7424/StoryVault-html-css).

---

## Tech stack

| Layer | Stack |
|---|---|
| Frontend | React 19, React Router 7 (HashRouter) |
| Database | Firebase Firestore |
| Build | Vite 7 |
| Styling | CSS Modules, one per component and page |
| Linting | ESLint 9 |

---

## How it works

**Data comes from Firestore, not from the bundle.** A single hook, `useStories`, fetches the `stories` collection and returns `{ stories, loading }`. It accepts an optional category slug and, when given one, queries with `where("categorySlugs", "array-contains", categorySlug)`.

**Two different fetch patterns.** The collection page pulls every story through the hook. The home page does its own query, ordered by `createdAt` descending and limited to four, so the newest work is what a visitor sees first. The story page fetches a single document by its Firestore ID and splits `content` on newlines to render paragraphs.

**HashRouter, deliberately.** The app uses `HashRouter` rather than `BrowserRouter`, so routes live after a `#` and the site works on a static host without any rewrite rules. It costs a slightly uglier URL and buys a deploy that can't 404 on refresh.

**Firebase config comes from environment variables.** `src/firebase.js` reads six `VITE_FIREBASE_*` values, so no keys are committed to the repository.

### Story documents

The app reads these fields from each document in the `stories` collection:

| Field | Type | Used for |
|---|---|---|
| `title` | string | Headings and card titles |
| `excerpt` | string | Card preview text |
| `categorySlugs` | array of strings | Genre tags, and the category filter |
| `content` | string | Full text; newlines become paragraphs |
| `createdAt` | timestamp | Ordering the home page |

---

## Running locally

**Requirements:** Node.js 18+ and a Firebase project with Firestore enabled.

```bash
git clone https://github.com/Rajdeep7424/StoryVault.git
cd StoryVault
npm install
```

Create a `.env` file in the project root:

| Variable | Where to find it |
|---|---|
| `VITE_FIREBASE_API_KEY` | Firebase console → Project settings → Your apps |
| `VITE_FIREBASE_AUTH_DOMAIN` | same |
| `VITE_FIREBASE_PROJECT_ID` | same |
| `VITE_FIREBASE_STORAGE_BUCKET` | same |
| `VITE_FIREBASE_SENDER_ID` | same |
| `VITE_FIREBASE_APP_ID` | same |

```bash
npm run dev
```

The app runs at `http://localhost:5173`.

To build for production:

```bash
npm run build
```

---

## Known limitations

- **The category filter is written but not wired up.** `useStories` accepts a slug and queries correctly, but the collection page calls it with no argument, so every story is always shown. There's no UI to choose a genre yet.
- **The contact form doesn't submit.** It renders the fields and has no handler or action, so nothing is sent. The HTML version posted to Formspree; this one lost that.
- **Firebase Auth is initialised but unused.** `getAuth` is imported and exported in `src/firebase.js`, but there's no login, and Firestore is currently open to reads.
- **No tests.** There's linting and a build, but nothing that verifies behaviour.

---

## Note on how it was built

The React rewrite — components, routing, the data hook and the styling — is mine. The original static version it replaced is linked above.
