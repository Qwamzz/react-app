# React App

My first React project, a small app I used to learn how React components handle
state and browser events.

## What it covers

- **Class components:** `App` extends `React.Component` and keeps its data in
  `this.state`
- **Event handling:** the buttons and text respond to `onClick`,
  `onMouseOver` and `onCopy` events
- **Controlled forms:** `newapp.js` binds a text input to state with `onChange`
  and handles the form with `onSubmit` and `preventDefault()`
- **Styling:** plain CSS in `App.css`

## Files

| File | Purpose |
|---|---|
| [`App.js`](App.js) | Component with click, hover and copy event handlers |
| [`newapp.js`](newapp.js) | Component with a controlled input and form submission |
| [`App.css`](App.css) | Styles for the app |

## Running it

These files are the `src` code of a standard React project. To run them:

```bash
npx create-react-app react-app
cd react-app
# copy App.js, newapp.js and App.css from this repository into src/
npm start
```

Open `http://localhost:3000`, then open the browser console to see the messages
the event handlers log.
