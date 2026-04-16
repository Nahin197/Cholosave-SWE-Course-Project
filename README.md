# 💰 CholoSave

**CholoSave** is a collaborative savings and investing platform that empowers friends or community members to form savings groups, invest together, request emergency funds, and make decisions democratically. Built with **Laravel**, **Tailwind CSS**, and a modular **frontend-backend API** design, it aims to revolutionize group-based financial planning.

---

## 🚀 Features

* 👥 Create or Join Savings Groups
* 🎯 Set Group Goals & Milestones
* 💬 Group Voting for Key Decisions (loan requests, membership, investments)
* 💸 Emergency Fund Request & Approval System
* 🧠 AI-Powered Investment Suggestions *(Bangladesh-focused)*
* 📟 Track Payments, Contributions & Investment Profits
* 📊 Leaderboard for Top Performing Groups
* 🛡️ Secure OTP-Verified Payment Gateway
* 🢑 Group Chat and Notifications
* 📄 Generate Group & Individual Investment Reports (PDF)
* 📚 Forum for Discussions on Finance & Investment

---

## 🧠 Project Architecture

```
Frontend (HTML, Tailwind, JS)
        |
     API Layer
        |
Backend (Laravel)
        |
Database (MySQL)
```

* **Frontend**: Clean and responsive UI built with HTML, TailwindCSS, and JavaScript.
* **Backend**: Laravel-powered REST API handling authentication, group logic, payments, and notifications.
* **Database**: MySQL (XAMPP) for user/group/payment records.

---

## 🛠️ Installation & Setup

### Prerequisites

* PHP 8.x
* Composer
* MySQL (e.g., XAMPP)
* Node.js & npm (for frontend assets)

### Clone the Repository

```bash
git clone https://github.com/yourusername/cholosave.git
cd cholosave
```

### Backend Setup

```bash
composer install
cp .env.example .env
php artisan key:generate
```

* Configure your `.env` file with database and mail credentials.
* Run migrations:

```bash
php artisan migrate
php artisan db:seed  # Optional, if seeders available
```

### Frontend Setup

```bash
npm install
npm run dev
```

---

## 🌐 API Overview

CholoSave uses a REST API for communication between frontend and backend.

### Sample Endpoints

| Method | Endpoint                  | Description                       |
| ------ | ------------------------- | --------------------------------- |
| POST   | `/api/login`              | User login                        |
| GET    | `/api/groups`             | View all groups                   |
| POST   | `/api/groups`             | Create a new group                |
| POST   | `/api/payment/submit`     | Submit group payment              |
| POST   | `/api/emergency/request`  | Request emergency fund            |
| POST   | `/api/investment/suggest` | Get AI investment recommendations |

---

## 👨‍💻 Contributors

* **Montasir** – Team Lead, Backend & Payment Gateway
* **Nahin** – Frontend Developer
* **Mahi** – Group Features & UI
* **Imran** – AI Investment API Integration

---



---

## 📌 To-Do / Roadmap

* [ ] Improve AI investment model accuracy
* [ ] Add mobile responsiveness to all views
* [ ] Deploy on shared server (e.g., cPanel or Vercel + Laravel backend on VPS)
* [ ] Add Two-Factor Authentication (2FA)
* [ ] Integrate real-time messaging for group chat
* [ ] Add user activity timeline and audit logs
* [ ] Build notification system (email + in-app)
* [ ] Admin dashboard for monitoring system health
* [ ] User tutorial or onboarding screens
* [ ] Add dark mode option
* [ ] API documentation with Swagger or Postman collection

---

## 🖼️ Screenshots

> *Coming soon!*

---

## 🌍 Demo / Deployment

> *Live demo link will be added here once deployed.*

---

## 👨‍💻 Developers

CholoSave was built as a **System Analysis & Design** course project by a dedicated team of two developers from Bangladesh.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/Nahin197.png" width="120" style="border-radius: 50%" alt="Nahin"/>
      <br/>
      <h3>Md. Khademul Islam Nahin</h3>
      <p><strong>Full-Stack Developer</strong></p>
      <p>Architected the core platform including group management, loan system, leaderboard,real-time group chat,forum .</p>
      <br/>
      <a href="https://github.com/Nahin197">
        <img src="https://img.shields.io/badge/GitHub-Nahin197-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
      </a>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/Irfanuzzaman-Montasir.png" width="120" style="border-radius: 50%" alt="Irfan"/>
      <br/>
      <h3>Irfanuzzaman Montasir</h3>
      <p><strong>Full-Stack Developer & Project Lead</strong></p>
      <p>Developed key modules including group member dashboard, payment processing, withdrawal system, investment tracking.</p>
      <br/>
       <a href="https://github.com/Irfanuzzaman-Montasir">
        <img src="https://img.shields.io/badge/GitHub-Irfan-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
      </a>
    </td>
      </td>  
       <br/>
  <td align="center" width="50%">
      <img src="https://github.com/imran-bhuiyan.png" width="120" style="border-radius: 50%" alt="Imran"/>
      <br/>
      <h3>Md. Abdullah Al Imran</h3>
      <p><strong>Full-Stack Developer</strong></p>
      <p>Admin Panel,Ai System</p>
      <a href="https://github.com/imran-bhuiyan">
        <img src="https://img.shields.io/badge/GitHub-Imran-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
      </a>
    </td>
  </tr>
</table>


---

## 🗣️ Feedback & Contributions

We welcome feedback, feature requests, and contributions! Feel free to fork this repo, create a branch, and submit a pull request.

For major changes, please open an issue first to discuss what you would like to change.

---

## 🙌 Support

If you find this project helpful, please give us a ⭐ on GitHub. It really helps!

Feel free to open issues for bugs or feature requests. We’d love your input!
