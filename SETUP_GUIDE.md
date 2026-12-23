# Setup Guide

Step-by-step notes for the three things we need to submit: a MongoDB Atlas database, a public GitHub repo, and the Google Form.

## Part 1: Create a Free MongoDB Atlas Cluster

1. Go to https://www.mongodb.com/cloud/atlas and sign up for a free account (the M0 free tier is enough).

2. After logging in, click "Build a Database" and pick the **M0 Free** plan.

3. Pick a cloud provider and a region close to you (Ireland or Frankfurt work fine for Pakistan), then click "Create Deployment".

4. Atlas asks you to create a database user. Pick a username (for example `campususer`) and a password. **Save both somewhere, you need them in step 7.**

5. When it asks about network access, click "Add My Current IP Address". If your IP changes later (university wifi often does), come back to Network Access and add the new one. You can also allow access from anywhere with `0.0.0.0/0` if it keeps breaking, this is fine for a class assignment.

6. Once the cluster is created, click "Connect" on the cluster card, then choose "Drivers" as the connection method.

7. Copy the connection string it shows. It looks like this:

   ```
   mongodb+srv://campususer:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```

8. Replace `<password>` (including the angle brackets) with your real database user password.

9. Create a file named `.env.local` in the project root (same folder as package.json) and paste the string in:

   ```
   MONGODB_URI=mongodb+srv://campususer:YourRealPassword@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```

10. Test it:

    ```
    npm run seed
    ```

    If it prints "Done. Added: 5 students...", the connection works. You can also open your cluster in Atlas, click "Collections", and see the `campus_resources` database with the four collections.

## Part 2: Push the Project to GitHub (Without .env.local)

1. Create a new repository on GitHub. Click the "+" at the top right, then "New repository". Name it something like `campus-resource-manager`, keep it **Public** (the submission form needs a public link), and do NOT add a README from the website (we already have one).

2. In your project folder, check that `.env.local` is ignored:

   ```
   git status
   ```

   `.env.local` should NOT appear in the list. Only `.env.local.example` shows up, which is safe because it has a fake password.

3. Commit and push:

   ```
   git init
   git add .
   git commit -m "first commit, campus resource manager with 4 collections and full crud"
   git branch -M main
   git remote add origin https://github.com/<your-username>/campus-resource-manager.git
   git push -u origin main
   ```

4. Check the repo page on GitHub. Open `.env.local.example` to confirm it only has the placeholder, and confirm there is no `.env.local` file anywhere in the repo.

Suggested commit messages if you split the work:

- `add mongoose models and db connection`
- `add api routes for all four collections`
- `add dashboard with tabs and crud buttons`
- `add seed script and readme`

## Part 3: Fill Out the Google Form

Open the submission form and fill in:

1. **Group members and registration numbers**: Roshaan (24014119-223), Umer Farooq (24014119-116), Roha Ali (24014119-250).

2. **GitHub repository link**: paste the URL of your public repo, for example `https://github.com/<your-username>/campus-resource-manager`.

3. **.env.local file**: the form asks for its contents. Paste this (with your real connection string). This is fine because the form is private, it is only GitHub that must never see it:

   ```
   MONGODB_URI=mongodb+srv://campususer:YourRealPassword@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```

4. **Previous submissions**: we did not submit Assignment 3 before, so leave those fields blank unless the form marks them required.

5. Submit before the deadline and take a screenshot of the confirmation page, just in case.

## Quick Checklist Before Submitting

- [ ] `npm install` works on a fresh clone
- [ ] `.env.local` created with the real Atlas URI
- [ ] `npm run seed` fills all four tables
- [ ] `npm run dev` starts and http://localhost:3000 shows all four tabs
- [ ] Add, Update and Delete work on every table
- [ ] Repo is public and `.env.local` is not in it
- [ ] Google Form submitted with repo link and .env.local contents
