# StudentID_COMP3123-exec04

Replace **StudentID** with your actual ID everywhere (folder name, ZIP, repo).

## Requirements
- Node.js 18+
- npm

## Setup
```bash
npm install
npm run dev    # auto-reload with nodemon
# or
npm start
```

## Endpoints
- `GET /hello` → `"Hello Express JS"` (text/plain)
- `GET /user?firstname=John&lastname=Doe` → `{"firstname":"John","lastname":"Doe"}` (defaults to Pritesh/Patel if missing)
- `POST /user/:firstname/:lastname` → `{"firstname":"John","lastname":"Doe"}`
- `POST /users` with JSON array body:
  ```json
  [
    {"firstname":"Pritesh","lastname":"Patel"},
    {"firstname":"John","lastname":"Doe"},
    {"firstname":"John","lastname":"Rome"}
  ]
  ```

## Static file
`public/instruction.html` is served at:  
`http://localhost:3000/instruction.html`

## Screenshot checklist (Postman or curl)
- `GET /hello` success
- `GET /user` with and without query params
- `POST /user/:firstname/:lastname`
- `POST /users` with an array body (and a screenshot if you test with invalid body to show error handling)
- Browser screenshot of `/instruction.html` loading
- Any errors you hit (optional but okay per rubric)

## How to ZIP (Windows)
- Rename folder to `YOURID_COMP3123-exec04`
- Right-click folder → Send to → Compressed (zipped) folder  
- Ensure the ZIP name is exactly `YOURID_COMP3123-exec04.zip`

## GitHub
1. Create a public repo named `YOURID_COMP3123-exec04`.
2. Commit all files (except `node_modules`).
3. Push and submit the repo link.
