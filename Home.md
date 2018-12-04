Welcome to the RPNow wiki! This is for developers who want to contribute to RPNow, but aren't sure where to start.

RPNow is a simple Node.js app. It uses SQLite, which means that all data is persisted to a single file, and no extra database server is required. Simply run `npm install` to install the app's dependencies, and then `npm start` to start the server. You should then be able to load RPNow in your browser at `http://localhost:13000`.

Here is the structure of the project as it is right now:

* `src/index.js`: The entrypoint.
* `src/index.spec.js`: Some old tests that don't work anymore, don't worry about this
* TODO: complete this document