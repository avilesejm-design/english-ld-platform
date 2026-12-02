# English L&D Platform - Level Tracker Demo 🚀

This project is a functional prototype designed to demonstrate an optimized **User Experience (UX) for Learning & Development (L&D)** environments. It focuses on reducing learner friction while maintaining robust data persistence.

## 🧠 UX Strategy for Learning
* **Non-Punitive Feedback**: Instead of standard "Pass/Fail" screens, the platform uses a "Learning Review" system with amber-colored cards to highlight areas for improvement without discouraging the student.
* **Frictionless Access**: Implementation of an email-only login (Magic Entry) to allow immediate access to learning paths while maintaining cross-device progress synchronization.
* **Keyboard Accessibility**: Full support for the `Enter` key throughout the login and testing flow to ensure a "flow state" during high-concentration tasks.

## 🛠️ Technical Stack
* **Frontend**: Vanilla JavaScript with Plus Jakarta Sans typography for high readability.
* **Backend-as-a-Service**: Integrated with **Supabase** for real-time history tracking and question bank management via RPCs.
* **Deployment**: Hosted on Netlify with automated CI/CD via GitHub.

## 📊 Business Logic
The platform tracks 5-question intervals to determine CEFR levels (A1 to C2). It features an adaptive logic where:
* **Score >= 3**: Level cleared, invites the user to the next challenge.
* **Score < 3**: Identifies the current steady level and suggests a retake to reinforce knowledge.

---
*Developed as a UX/L&D technical demonstration.*
