# 10X CRM

A browser-based CRM (Customer Relationship Management) system built with vanilla JavaScript for sales managers. It provides authentication, persistent client management, dashboard statistics, notes, reminders, profile settings, and theme switching without a framework.

## Features

- User registration and login with validation
- Protected routes with auth guard
- Dashboard with live stats and clock
- Clients list with search, filter, sort
- Add / Delete clients (POST / DELETE to DummyJSON API)
- Client details with notes and reminders
- Profile editing and password change
- Dark / Light theme toggle
- All data persisted in localStorage

## Tech Stack

- HTML5, CSS3 (custom variables, responsive)
- Vanilla JavaScript (ES6+)
- DummyJSON API (https://dummyjson.com)
- localStorage for state persistence
- Deployment target: Vercel or Netlify

## How to Run

1. Clone or download the repository.
2. Open the project folder in VS Code.
3. Start it with Live Server (recommended) and open `index.html`.
4. Register an account, log in, and start using the CRM.

## Live Demo

**Before submission:** replace this line with your working Vercel or Netlify URL.

## Test Account

The app automatically creates this test account in every fresh browser:

- Email: `demo@test.com`
- Password: `demo1234`

You can also register a separate account from the Sign Up page.

## Credits

Built by Inna for the 10X JavaScript final exam. AI tools were used for planning and code assistance; all generated code was reviewed, tested, and adapted for the PRD.

## Security Note

This is a frontend-only educational project. Passwords are stored in `localStorage` only because the PRD does not include a backend; a production application must store hashed passwords securely on a server. User-provided text is escaped before HTML rendering to prevent stored XSS.
