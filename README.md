# Bioelevatex UI

React + TypeScript front‑end for BioelevateX with student interest flow, admin evaluation workflows, and registration.

## Tech Stack

- React 18 + TypeScript
- Material UI (MUI)
- Redux Toolkit
- React Router v6
- Axios

## Features

- Student Interest form (V1 + V2)
- OTP verification (email)
- Admin dashboard with candidate list and evaluations
- Evaluation form with structured sections and scoring
- Evaluations list with pagination and details modal
- Register flow with interest ID route

## Routes

- /student/interest
- /student/interest-v2
- /login
- /register/:interestId
- /admin (protected)
- /admin/evaluation/:interestId (protected)
- /student/dashboard (protected)

## Environment Variables

Create a .env file if needed:

- REACT_APP_API_BASE_URL=https://bioelevatexapi.azurewebsites.net/v1
- REACT_APP_RECAPTCHA_SITE_KEY=your_site_key

## Getting Started

### Prerequisites

- Node.js 16+ recommended: https://nodejs.org/en/download
- npm

### Install

1. Install dependencies:

	npm install

### Run

1. Start development server:

	npm start

The app runs at http://localhost:3000

### Build

	npm run build

## Project Structure (high level)

src/
- api/            Axios services and endpoints
- components/     Feature components (admin, auth, student, shared)
- store/          Redux slices
- App.tsx         Routes + theme

## Notes

- Admin and student routes are role‑protected.
- Register is public but redirects if already authenticated.