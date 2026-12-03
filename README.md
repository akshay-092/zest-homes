# Zest Homes

A real estate website where people can browse homes, book viewings and submit listings. Built with React, Node.js, Express and MongoDB.

## Clone and run

```sh
git clone https://github.com/akshay-092/zest-homes.git
cd zest-homes
npm run setup
npm run seed
npm run dev
```

Open:

- Website: http://localhost:5173
- Admin panel: http://localhost:5175

### Demo login

| Account | Email | Password |
| --- | --- | --- |
| Demo user | demo@example.com | Demo12345! |
| Admin | admin@example.com | The `ADMIN_PASSWORD` value in `backend/.env.local` |

## What is included

- Website for browsing and listing properties
- Admin panel to manage listings, users and reviews
- API server with MongoDB database
- AI-powered property search

## Tech stack

React, TypeScript, Tailwind CSS, Node.js, Express, MongoDB

## How it works

```mermaid
flowchart LR
    Visitor([Visitor]) --> Website[Website<br/>React]
    Admin([Administrator]) --> Panel[Admin panel<br/>React]
    Website --> API[API<br/>Express]
    Panel --> API
    API --> DB[(MongoDB)]
    API -.-> ImageKit[ImageKit<br/>photos]
    API -.-> Brevo[Brevo<br/>email]
    API -.-> NVIDIA[NVIDIA<br/>AI analysis]
    API -.-> Firecrawl[Firecrawl<br/>listing search]
```

The website and admin panel both talk to the same API. The API stores data in MongoDB. Visitors browse properties on the website, while administrators manage listings, users and reviews from the separate admin dashboard. Solid lines are required. Dotted lines are optional services.

## Screenshots

<table>
  <tr>
    <td>
      <img src="Images/home.png" alt="Home" width="400" />
    </td>
    <td>
      <img src="Images/properties.png" alt="Properties" width="400" />
    </td>
  </tr>
  <tr>
    <td>
      <img src="Images/property-details.png" alt="Property details" width="400" />
    </td>
    <td>
      <img src="Images/ai-hub.png" alt="AI Property Hub" width="400" />
    </td>
  </tr>
  <tr>
    <td>
      <img src="Images/dashboard.png" alt="Dashboard" width="400" />
    </td>
    <td>
      <img src="Images/admin-panel.png" alt="Admin panel" width="400" />
    </td>
  </tr>
  <tr>
    <td>
      <img src="Images/listings-management.png" alt="Listings management" width="400" />
    </td>
    <td>
      <img src="Images/settings.png" alt="Settings" width="400" />
    </td>
  </tr>
</table>

## Project structure

```text
zest-homes/
├── frontend/          Public website (React + TypeScript)
│   ├── src/pages/       One file per page
│   ├── src/components/  Page sections and shared UI
│   └── src/services/    Calls to the API
├── admin/             Admin panel (React + TypeScript)
│   ├── src/features/    One folder per admin section
│   └── src/components/  Tables, forms and shared UI
├── backend/           API (Express + Mongoose)
│   ├── routes/          URLs
│   ├── controller/      Request handling
│   ├── services/        Business rules, AI and email
│   ├── models/          Database structure
│   ├── middleware/      Login checks, validation and rate limits
│   ├── scripts/         Seed data and maintenance tools
│   └── tests/           API tests
├── shared/contracts/  Validation rules used by every app
├── scripts/           The root npm commands
├── docs/              Guides
└── Images/            README screenshots
```

Built by [Akshay Makwana](https://github.com/akshay-092).
