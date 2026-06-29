# ZERA EDU - Enterprise Academic Infrastructure Platform

ZERA EDU is a next-generation academic resourcing and marketplace platform designed to bridge student demand with verified, high-quality home tutors. It simplifies tutor matchmaking, coordinates schedule timing slots, manages geolocation boundaries, and records secure attendance logs.

## 🚀 Key Features

- **Hyper-Localized Matchmaking:** Radial search algorithms that allow tutors to define strict service regions (e.g., 3km, 5km, or 10km radius boundaries).
- **Multi-Parametric Filter Registry:** Instantly search and filter verified teachers based on standard/grade (Grade 10, Grade 12), subject (STEM, Languages, Test Prep), and preferred availability slots.
- **Ecosystem Portals:**
  - **Student Portal:** Browse local tutors, request callbacks, and complete session allocations.
  - **Faculty Operations Console:** Set availability, upload demo lectures (YouTube embedding), adjust geo-radiuses, and monitor attendance sign-offs.
  - **Admin Override Control:** Global booking ledger override controls, financial volume monitoring, and tutor onboarding queues.
- **OTP-Verified Attendance Ledger:** An integrated session register utilizing OTP security checks to confirm present/absent schedules.
- **Subscription Tier Infrastructure:** Multi-tier support for basic usage, Pro (Velocity Premium) slots, and Institutional seats.

## 🛠️ Technology Stack

- **Frontend Core:** Semantic HTML5, Vanilla JavaScript, CSS3
- **CSS Framework:** Tailwind CSS Engine (via CDN)
- **Icons Library:** Lucide Vector Icons
- **Interactive Calendar:** FullCalendar.js for the attendance matrix

## 📂 Project Structure

```text
zeraedu/
├── index.html       # Public Landing & Tutor Search Portal
├── app.html         # Integrated Application Runtime (Student, Teacher, Admin portals)
├── logo.png         # Official Platform Logo
├── README.md        # Project Documentation
└── .gitignore       # Git Ignored Files
```

## 💻 Local Quickstart

1. Clone this repository:
   ```bash
   git clone https://github.com/developerrhai/zera-edu.git
   ```
2. Navigate to the project directory:
   ```bash
   cd zera-edu
   ```
3. Open `index.html` directly in any modern web browser or run it with a local live server extension to explore the platform runtime.
