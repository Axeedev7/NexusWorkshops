# NexusWorkshops — Academic Workshop Management System

A responsive, single-page **Academic Workshop Management System** built to replace fragmented spreadsheets with real-time seat capacity enforcement, role-based access control (RBAC), and instant pass generation.

## Features

- **Role-Based Access Control (RBAC):** Instant toggle between **Student Attendee** mode (browse, filter, reserve passes) and **Admin Organizer** mode (full CRUD management & approval workflows).
- **Zero-Overbooking Engine:** Dynamically tracks seat allocations and automatically locks registration controls once maximum workshop capacity is reached.
- **Real-Time Filtering & Search:** Filter masterclasses by keyword, discipline (Web Dev, AI, Cloud, Cybersecurity, UI/UX), modality (Online, In-Person, Hybrid), and seat availability.
- **State Progression Workflow:** Tracks student registrations through `Pending` ➔ `Confirmed` ➔ `Cancelled` states with automatic seat recalculation.
- **Client-Side Persistence:** Uses browser `localStorage` to persist workshops, student passes, active roles, and Dark/Light theme preferences across sessions.
- **Strict Input Validation:** Enforces HTML5 and Regex validation on university roll numbers, email addresses, and phone numbers.

## Tech Stack

- **Structure:** Semantic HTML5
- **Styling:** Custom CSS3 (Glassmorphism UI, CSS Variables, Responsive Grid/Flexbox, Dark & Light Mode)
- **Logic:** Vanilla JavaScript (ES6+)
- **Storage:** Web `localStorage` API

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR-USERNAME/nexus-workshops.git](https://github.com/YOUR-USERNAME/nexus-workshops.git)  
