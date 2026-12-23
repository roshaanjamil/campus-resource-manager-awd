# Campus Resource Manager

A simple full-stack web app for our Advanced Web Development Assignment 4. It manages four MongoDB collections (Students, Courses, Instructors, Enrollments) with add, update and delete on every row.

Built with Next.js (App Router), JavaScript, Tailwind CSS, Mongoose and MongoDB Atlas.

## Group Members

| Name | Registration No. |
| --- | --- |
| Roshaan | 24014119-223 |
| Umer Farooq | 24014119-116 |
| Roha Ali | 24014119-250 |

## What It Does

- Shows all four tables on one dashboard with tabs.
- Every row has working Update and Delete buttons. Update opens an inline edit row with the current values already filled in.
- An Add Record button sits above each table for adding test data.
- A seed script fills each table with 4 to 5 sample rows.

## Tech Used

- Next.js 15 (App Router)
- JavaScript (no TypeScript)
- Tailwind CSS
- Mongoose ODM
- MongoDB Atlas

## How to Run

1. Make sure Node.js (18 or newer) is installed.

2. Clone the repo:

   ```
   git clone <repo-url>
   cd campus-resource-manager
   ```

3. Install packages:

   ```
   npm install
   ```

4. Create your `.env.local` file in the project root:

   ```
   MONGODB_URI=mongodb+srv://username:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```

   Replace it with your own Atlas connection string (see SETUP_GUIDE.md for how to get one).

5. Seed the sample data:

   ```
   npm run seed
   ```

6. Start the app:

   ```
   npm run dev
   ```

7. Open http://localhost:3000 in your browser.

## Folder Structure

```
campus-resource-manager/
├── app/
│   ├── api/
│   │   ├── students/route.js         GET, POST
│   │   ├── students/[id]/route.js    PUT, DELETE
│   │   ├── courses/route.js
│   │   ├── courses/[id]/route.js
│   │   ├── instructors/route.js
│   │   ├── instructors/[id]/route.js
│   │   ├── enrollments/route.js
│   │   └── enrollments/[id]/route.js
│   ├── globals.css
│   ├── layout.js
│   └── page.js                       dashboard with tabs
├── components/
│   ├── Navbar.js
│   ├── DataTable.js                  reusable table with add/update/delete
│   ├── StudentsTable.js
│   ├── CoursesTable.js
│   ├── InstructorsTable.js
│   └── EnrollmentsTable.js
├── lib/
│   ├── db.js                         mongoose connection
│   └── models/
│       ├── Student.js
│       ├── Course.js
│       ├── Instructor.js
│       └── Enrollment.js
├── scripts/
│   └── seed.mjs
├── .env.local.example
├── .gitignore
└── package.json
```

## API Routes

| Method | Route | What it does |
| --- | --- | --- |
| GET | /api/students | list all students |
| POST | /api/students | add a student |
| PUT | /api/students/[id] | update a student |
| DELETE | /api/students/[id] | delete a student |
| GET | /api/courses | list all courses |
| POST | /api/courses | add a course |
| PUT | /api/courses/[id] | update a course |
| DELETE | /api/courses/[id] | delete a course |
| GET | /api/instructors | list all instructors |
| POST | /api/instructors | add an instructor |
| PUT | /api/instructors/[id] | update an instructor |
| DELETE | /api/instructors/[id] | delete an instructor |
| GET | /api/enrollments | list all enrollments |
| POST | /api/enrollments | add an enrollment |
| PUT | /api/enrollments/[id] | update an enrollment |
| DELETE | /api/enrollments/[id] | delete an enrollment |

## Notes

- Deleting a student or course also deletes their enrollments, so no orphan records are left behind.
- Roll numbers, course codes and instructor emails must be unique. The API returns a clear error if you add a duplicate.
- `.env.local` is in `.gitignore`, so the database password never gets pushed to GitHub.
