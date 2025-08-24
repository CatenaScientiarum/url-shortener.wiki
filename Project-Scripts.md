---
<p align="center">
  <img src="https://www.dropbox.com/scl/fi/6ynioj0e76n4l5q5aw087/.jpg?rlkey=o6ggu24i43oxcjemj7i5villn&st=u45b6ffp&raw=1" alt="alt" width="500"/>
  <p align="center">📖 Project Wiki — Helper Scripts Documentation</p>
  <p align="center">All scripts are designed to simplify <b>setup</b>, <b>launch</b>, and <b>fixing issues</b>.</p>
</p>

---

# 📜 Scripts Overview

This project provides a set of npm scripts divided into **User Scripts** (for normal usage) and **Developer Scripts** (for maintenance/debugging).  

---

### 👤 User Scripts

🧭 **guide**
```bash
npm run guide
```
Interactive menu-based launcher.
Checks dependencies automatically.
Provides role selection (User / Dev).
Allows manual or automatic launch.
Suggests fixes if something fails.

💡 Recommended way to start the project.

---

🚀 **launch**
```bash
npm run launch
```
Starts both backend and frontend:

* **Backend** → npm run dev in /backend
* **Frontend** → npm run dev in /frontend (port 5555)

---

🖥️ **launch:backend**

```bash
npm run launch:backend
```
*Starts only the backend service.*

---

🌐 **launch:frontend**

```bash
npm run launch:frontend
```
*Starts only the frontend (Vite on port 5555).*

---
🛠️ **Developer / Maintenance Scripts**



```bash
npm run install-all
```

**Installs dependencies for the whole project:**

* Root
  -    backend
  -    frontend

---
🧹 **clean-all**

```bash
npm run clean-all
```
**Removes everything to ensure a clean state:**

* All `node_modules`
* All `package-lock.json` files
* Clears `npm cache`
* Use if dependencies break or installation fails.

---

🔧 **fix**

```bash
npm run fix
```
**Performs a global npm repair:**

* Cleans npm cache
* Updates npm globally to the latest version
* Use this after `clean-all` if errors persist.

---

📝 **Recommended Workflow**

Install dependencies:

```bash
npm run install-all
```

**If errors appear:**
* Run `npm run clean-all`
* Run `npm run fix`
* Retry `npm run install-all`

**Start the project:**
```bash
npm run launch
```
**For a guided experience:**
```bash
npm run guide
```


# 🤝 Developer Notes

* Use `guide` → **Dev Mode** to quickly:

    * Launch backend/frontend separately

    * Run install-all / clean-all / fix

    * Debug project startup issues

* Scripts are designed to keep workflow simple, consistent, and recoverable.

---

# ❓ FAQ / Troubleshooting

**Q: Frontend or backend doesn’t start**

* Make sure all dependencies are installed:

```bash
npm run install-all
```

* If still fails:

```bash
npm run clean-all
npm run fix
npm run install-all
```
**Q: “vite” or “nodemon” not found**

```bash
npm run install-all
```

* Or use `guide` menu → `Dev` → `Fix npm`

**Q: I want to start only one part of the project**

* Backend only:

```bash
npm run launch:backend
```

* Frontend only:

```bash
npm run launch:frontend
```

**Q: How to reset project completely**

```bash
npm run clean-all
npm run install-all
```


