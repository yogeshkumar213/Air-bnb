# Awas (Airbnb) — Full-Stack Property Listings Platform

**Node.js • Express • MongoDB • EJS • Passport.js**

Awas is a full-stack property listing and rental platform inspired by Airbnb, featuring search and category filters, user authentication, CRUD operations for listings, and reviews.

🔗 **Live Demo:** [air-bnb-5k2p.onrender.com/listings](https://air-bnb-5k2p.onrender.com/listings)

---

## 🔑 Key Features
- **Browse, Search & Filter:** Explore property listings with search and filtering options.
- **Session-Based Authentication:** Secure user signup, login, and logout powered by **Passport.js**.
- **Full CRUD for Listings:** Authenticated users can create, edit, and delete their own property listings with authorization checks.
- **Reviews & Ratings:** Users can post and manage reviews on listings.
- **Responsive UI:** Server-rendered pages built with EJS templates and clean styling.

---

## 🛠️ Tech Stack
| Layer | Technologies |
| :--- | :--- |
| **Frontend** | EJS, HTML5, CSS3, Bootstrap / JavaScript |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB, Mongoose |
| **Authentication** | Passport.js (session-based auth) |
| **Deployment** | Render |

---

## ⚙️ Local Setup

```bash
# 1. Clone the repository
git clone [https://github.com/yogeshkumar213/Airbnb.git](https://github.com/yogeshkumar213/Airbnb.git)
cd Airbnb

# 2. Install dependencies
npm install

# 3. Configure environment variables
# Create a .env file with your MongoDB URI and session secret

# 4. Run the application
node app.js
