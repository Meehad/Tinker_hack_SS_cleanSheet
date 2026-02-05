Here is your cheat sheet converted into a clean, scannable Markdown format. I’ve added bold headers, a structured table, and code blocks to make it easy to read during a hackathon.

---

# 🚀 Tink Her Hack: Deployment & Git Cheat Sheet

**Welcome, Tinker!** This guide will help you move your code from your laptop to the world.

---

### 🏗️ 1. The Simple Website Structure

Before you deploy, ensure your project folder looks like this. The main file **must** be named `index.html`.

```plaintext
my-project/
├── index.html   <-- Your main page
├── style.css    <-- Your styling
├── script.js    <-- Your logic
└── assets/      <-- Your images

```

---

### 🌳 2. Version Control (The "Save" System)

#### **A. Using GitHub Desktop (Easiest)**

1. **File > New Repository:** Create a project on your laptop.
2. **Publish Repository:** Send it to GitHub.com.
3. **Changes Tab:** When you write code, you'll see it here.
4. **Commit:** Write a summary (e.g., *"Added a button"*) and click **Commit to main**.
5. **Push:** Click **Push origin** to send your changes to the cloud.

#### **B. Using Git Commands (Professional)**

Open your terminal inside your project folder:

| Command | Purpose |
| --- | --- |
| `git init` | Start a new local repository. |
| `git status` | See which files are changed/unsaved. |
| `git add .` | "Stage" all changes to be saved. |
| `git commit -m "Message"` | Save your changes with a note. |
| `git push origin main` | Send your code to GitHub. |
| `git pull` | Download changes from your teammates. |

---

### 🌐 3. Hosting Your Website (Choose One)

#### **Option A: GitHub Actions (Built-in)**

*Best if you want to keep everything inside GitHub.*

1. Go to your repo on **GitHub.com**.
2. Click **Settings > Pages**.
3. Under **Build and deployment > Source**, select **GitHub Actions**.
4. Click **"Static HTML"** (GitHub will suggest this).
5. Click **Commit Changes**. Your site will be live at `username.github.io/repo-name`.

#### **Option B: Vercel (Fastest & Most Popular)**

*Best for beginners who want a "Magic" experience.*

1. Login to **Vercel.com** using your GitHub account.
2. Click **Add New > Project**.
3. Click **Import** next to your GitHub repo.
4. Click **Deploy**. Done!

> **Bonus:** Every time you `git push`, your Vercel link updates automatically.

#### **Option C: Render (Best for Apps)**

*Best if you eventually add a Backend (Python/Node.js).*

1. Login to **Render.com** with GitHub.
2. Click **New +** and select **Static Site**.
3. Connect your GitHub repository.
4. Set **Build Command** to: (Leave empty for basic HTML).
5. Set **Publish Directory** to: `./` (or `.` ).
6. Click **Create Static Site**.

---

### 🆘 Common Fixes

* **Images not showing?** Check if your file name is `Image.jpg` vs `image.jpg`. Linux servers (GitHub/Vercel) care about capital letters!
* **404 Error?** Make sure your home page is named exactly `index.html`, not `Index.html` or `home.html`.
* **Changes not showing?** Hard refresh your browser using `Ctrl + F5`.

---

### 💡 Pro-Tip for the Hackathon

> **"Done is better than perfect."** Get a single `index.html` file live on a URL in the first 2 hours. Once the link works, keep adding features!

---

**Would you like me to generate a simple "Coming Soon" HTML/CSS template to help you get that first link live?**
