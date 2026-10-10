# Sri Ramachandra Notice Board

A college notice board web app with student/faculty signup, an admin panel, and a calendar view of events. Node.js/Express backend with MongoDB, static HTML/CSS/JS frontend.

![Login screen](noticeboard-home.png)

## Screenshots

| Login | Sign Up | Admin Dashboard |
|---|---|---|
| ![Login](noticeboard-home.png) | ![Sign Up](noticeboard-signup.png) | ![Dashboard](noticeboard-admin-dashboard.png) |

| Announcements | Calendar | User Management |
|---|---|---|
| ![Announcements](noticeboard-announcements.png) | ![Calendar](noticeboard-calendar.png) | ![User Management](noticeboard-users.png) |

## Features

- Email/password auth (JWT) with `student`, `faculty`, `admin` roles
- Admin accounts cannot be self-registered (created via seed script)
- Notices with title, body, department, priority, optional event date and image
- Calendar view (FullCalendar) driven by notices with an event date
- Image uploads via Multer (stored on disk under `uploads/`)
- Admin stats: total users, students, faculty, notices

## Tech Stack

- **Backend:** Node.js, Express, Mongoose, JWT, bcryptjs, Multer
- **Frontend:** Static HTML/CSS/JS (`client/`), served by Express
- **Database:** MongoDB

## Project Structure

```
client/    static frontend (index.html, client.js, user.js, admin.js, styles.css)
server/    Express app, routes, models, middleware, seed script
```

## Setup

### Prerequisites

- Node.js 18+
- MongoDB running locally or a connection string (e.g. MongoDB Atlas, or `docker run -p 27017:27017 mongo:6`)

### Install

```bash
cd server
npm install
```

### Configure environment

Create `server/.env`:

```
MONGO_URI=mongodb://localhost:27017/noticeboard
JWT_SECRET=change_me
PORT=5000
ADMIN_EMAIL=admin@college.edu
ADMIN_PASSWORD=Admin@123
```

### Seed an admin + sample users (optional)

```bash
npm run seed
```

### Run

```bash
npm start        # production
npm run dev      # nodemon, auto-reload
```

Open http://localhost:5000

## API Overview

| Method | Route | Description |
|---|---|---|
| POST | `/auth/register` | Sign up (`student`/`faculty` only) |
| POST | `/auth/login` | Login, returns JWT |
| GET | `/api/notices` | List all notices (public) |
| GET | `/api/notices/calendar` | Notices with event dates, as calendar events |
| POST | `/api/notices` | Create notice (auth required) |
| GET | `/api/admin/stats` | Dashboard stats (admin only) |

## License

MIT — see [LICENSE](LICENSE).

---

## Author

**Jeyadev R** · AI/ML Engineer & Full-Stack Developer · Chennai, India

- Portfolio: [jeyadev.dev](https://jeyadev.dev/projects/sret-noticeboard)
- GitHub: [@jeyadev-jd](https://github.com/jeyadev-jd)
- LinkedIn: [r-jeyadev](https://www.linkedin.com/in/r-jeyadev)

If this project is useful to you, a ⭐ on the repo helps others find it.
