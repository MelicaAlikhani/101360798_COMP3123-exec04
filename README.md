# 101316568_COMP3123-exec04

Express JS lab for COMP3123 exec04.

## Quick start
```bash
npm install
npm run dev   # auto-restarts with nodemon
# or
npm start
```

### Test endpoints
- GET `/hello` → returns plain text "Hello Express JS"
- GET `/user?firstname=John&lastname=Doe` → returns `{"firstname":"John","lastname":"Doe"}` (defaults to Pritesh/Patel if query missing)
- POST `/user/John/Doe` → returns `{"firstname":"John","lastname":"Doe"}`
- POST `/users` with JSON array body → echos the array
- Static file: open `/instruction.html`
