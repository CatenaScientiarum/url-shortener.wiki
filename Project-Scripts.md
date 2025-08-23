---
<p align="center">
  <img src="https://www.dropbox.com/scl/fi/6ynioj0e76n4l5q5aw087/.jpg?rlkey=o6ggu24i43oxcjemj7i5villn&st=u45b6ffp&raw=1" alt="alt" width="500"/>
  <p align="center">This page documents the helper scripts included in the project.</p>
  <p align="center">They are designed to simplify setup, maintenance, and fixing issues.</p>
</p>

---

## install-all

`npm run install-all`

Installs dependencies for:
- Root project  
- Backend (`/backend`)  
- Frontend (`/frontend`)  

---

## clean-all

`npm run clean-all`

Removes:
- All `node_modules` and `package-lock.json` files (root, backend, frontend)  
- Clears npm cache  

Useful if you face installation or dependency problems.

---

## fix

`npm run fix`

Performs a global fix:
- Cleans npm cache  
- Updates npm to the latest version globally  

Run this after `clean-all` if errors persist.

---

## launch

`npm run launch`

Starts the application:
- Backend (`/backend`) runs with `npm run dev`  
- Frontend (`/frontend`) runs with `npm run dev` on port `5555`  

---

# Usage Order

1. Run `npm run install-all`  
2. If errors appear:  
   - Run `npm run clean-all`  
   - Run `npm run fix`  
   - Retry `npm run install-all`  
3. Start the project with `npm run launch`

