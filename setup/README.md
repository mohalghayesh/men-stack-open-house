<h1>
  <span class="headline">Open House</span>
  <span class="subhead">Setup</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to start a working copy of the current auth template..


## 1. Start a new project

Open Git Bash (Windows) or Terminal (Mac). Go to your lectures folder.

Clone YOUR **current MEN auth template** OR the one shared by your instructor. The example URL below is the instructor's repository. Use your own repository URL unless your MEN Auth Template is incomplete.

```bash
git clone https://github.com/SEB-PT-10/men-auth-template.git open-house
cd open-house
```

> If your auth URLs have hyphens (for example, `/auth/sign-in`), you have an older version. Use the current template before continuing.

Remove the Git history of the template **only inside your new open-house folder**, then start your own repository.

```bash
rm -rf .git
git init
git branch -M main
```

Install necessary dependencies (this creates the `node_modules` folder) and open the repo:

```bash
npm install
code .
```

## 2. Connect the application

Confirm that `.gitignore` includes `.env` and `node_modules`.

Create `.env` (or use `.env.example` if your template has it).

```text
MONGODB_URI=
SESSION_SECRET=
```

Use a **new database** for this project - `open-house` (edit your connection string to name your database). 

Generate a session secret:

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Copy the result into `SESSION_SECRET`. Keep the values private.

## 3. Test the template

```bash
nodemon server.js
```

Open [http://localhost:3000](http://localhost:3000).

- Create an account.
- Visit the dashboard.
- Sign out and sign in again.
- Confirm that MongoDB is connected in your terminal.

If this does not work, fix it before adding new features.

```bash
git add .
git commit -m "Start Open House from auth template"
```

