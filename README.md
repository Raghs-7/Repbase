# RepBase 🏋️‍♂️

**RepBase** is a comprehensive, full-stack Gym Management and Workout Tracking platform. It provides a dual-purpose solution: a robust administrative dashboard for gym owners to manage their facilities, and a detailed "Hevy-clone" workout logger for members to track their fitness progress, volume, and personal records.

🎬 **[Watch the Project Explanation Video](https://www.youtube.com/watch?v=tKlzLjIbap8)**

## ✨ Features

### 🏢 For Gym Admins & Owners
* **Dashboard Analytics:** View real-time statistics on total members, active vs. expired memberships, and total trainers.
* **Member Management:** Add, update, and remove members. Handle membership plan assignments and track expiration dates.
* **Membership Plans:** Create custom plans (e.g., 1-month, 3-month) with specific prices and access levels.
* **Trainer Management:** Register trainers, assign specializations, and manage their schedules.
* **Revenue Tracking:** High-level developer dashboard to track total revenue across different gym branches.

### 💪 For Gym Members (Workout Tracker)
* **Workout Logging:** Create workout sessions and log exercises by sets, reps, and weight.
* **Automatic PR Tracking:** The system automatically detects and tags Personal Records (PRs) when you lift heavier weights than your previous sessions.
* **Workout History & Volume:** View detailed history of past workouts, total session durations, and calculate total weight volume moved per session.
* **Membership Status:** Check current active plans and remaining days right from the user portal.

## 🛠️ Tech Stack

**Frontend**
* **Framework:** React 19 + Vite
* **Styling:** Tailwind CSS + Autoprefixer
* **Icons:** Lucide React
* **HTTP Client:** Axios

**Backend**
* **Language:** Python
* **Framework:** Flask 
* **Database:** MySQL (`mysql.connector`)
* **Architecture:** Raw SQL queries wrapped in a custom `DatabaseManager` class utilizing transaction rollbacks and cascade deletions.

## 🚀 Getting Started

### Prerequisites
* Node.js (v18+)
* Python (3.8+)
* MySQL Server

### 1. Database Setup
1. Create a MySQL database named `repbase`.
2. Ensure you have the `authing` database set up if you are using the cross-database user authentication flow mentioned in the backend.
3. Update the database credentials in `main.py`:
   ```python
   self.db_config = {
       'host': 'localhost',
       'user': 'root', # Your MySQL username
       'password': 'your_password', # Your MySQL password
       'database': 'repbase'
   }
