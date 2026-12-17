# Teacher-Student Portal Server

REST API server (`portal_server`) built with **Express**, **PostgreSQL (`pg`)**, **JWT**, **Multer**, and **Cloudinary** supporting announcements, attendance, document uploads, and messaging.

## Tech Stack

- Node.js & Express
- PostgreSQL (`pg`)
- JWT Authentication
- Multer & Cloudinary Storage

## Project Structure

- `app.js` — Main Express server and PostgreSQL pool setup
- `migrate_*.js` / `db_setup_documents.js` — Schema migration & verification scripts

## Getting Started

```bash
git clone https://github.com/krishna-tech1/teacher-student-server.git
cd teacher-student-server && npm install
npm run dev
```

## License

Licensed under the [MIT License](./LICENSE).
