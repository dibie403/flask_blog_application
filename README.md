<div align="center">

<img src="assets/banner.png" alt="FlaskBlog" width="100%"/>

<br/>

### A full-featured blogging platform where users can write posts, share images, like, comment, reply and get notified in real time.

<br/>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web%20Framework-000000?style=for-the-badge&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Jinja2](https://img.shields.io/badge/Jinja2-Templates-B41717?style=for-the-badge&logo=jinja&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-2ea44f?style=for-the-badge)

[Features](#-key-features) •
[Screenshots](#-screenshots) •
[Tech Stack](#-technology-stack) •
[Getting Started](#-getting-started) •
[Database](#-database-design) •
[Contributing](#-contributing)

</div>

---

## 📖 About

**FlaskBlog** is a complete blogging web application built with **Flask** and **PostgreSQL**. Users can create an account, publish posts with images, and interact with each other through **likes, comments, replies and notifications**, everything you would expect from a modern blog.

It is a great starting point for anyone who wants to learn how a real-world Flask app is structured, or for developers who want a ready-made foundation for their own blogging platform.

---

## ✨ Key Features

| | Feature | Description |
|---|---|---|
| 🔐 | **Authentication** | Secure registration, login and logout, with hashed passwords and protected routes. |
| 👤 | **User Accounts & Profiles** | Every user gets a personal blog account and a profile page showing their posts and activity. |
| ✍️ | **Create, Edit & Delete Posts** | Authors have full control over their own posts. |
| 🖼️ | **Image Uploads** | Upload images alongside blog posts, and add a profile picture. |
| ❤️ | **Likes** | Like and unlike posts and comments. |
| 💬 | **Comments** | Join the discussion on any post. |
| ↩️ | **Replies** | Reply directly to comments with nested threads. |
| 🔔 | **Notifications** | Get notified when someone likes your post, comments, or replies to you. |
| 🗄️ | **PostgreSQL Database** | Reliable relational storage for users, posts, comments, likes and notifications. |
| 📄 | **Pagination** | Smooth browsing of posts, even with lots of content. |

---

## 📸 Screenshots

### 🏠 Home Feed
<div align="center">
  <img src="assets/home.png" alt="Home feed" width="90%"/>
</div>

### 📰 Post Page with Likes, Comments & Replies
<div align="center">
  <img src="assets/post.png" alt="Post page" width="90%"/>
</div>

### ✍️ Create a Post with Image Upload
<div align="center">
  <img src="assets/create-post.png" alt="Create post" width="90%"/>
</div>

### 🔔 Notifications & Profile
<div align="center">
  <img src="assets/notifications.png" alt="Notifications" width="90%"/>
</div>

> 💡 *These are illustrative previews. Replace them with real screenshots of your app by saving them in the `assets` folder with the same file names.*

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| **Backend** | Python, Flask |
| **Database** | PostgreSQL |
| **Templating** | Jinja2, HTML5, CSS3 |
| **Authentication** | Session-based login with password hashing |
| **File Storage** | Local image uploads |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- PostgreSQL installed and running
- `pip` and `git`

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt
```

### Set up the database

```sql
-- Open psql and run:
CREATE DATABASE flaskblog;
```

### Configure environment variables

Create a `.env` file in the project root:

```env
SECRET_KEY=your-super-secret-key
DATABASE_URL=postgresql://username:password@localhost:5432/flaskblog
UPLOAD_FOLDER=static/uploads
```

> 🔒 **Never commit your `.env` file.** Add it to `.gitignore`.

### Create the tables and run

```bash
# Create database tables (use the command that matches your setup)
flask db upgrade              # if you use Flask-Migrate
# or
python
>>> from app import db, create_app
>>> app = create_app()
>>> with app.app_context(): db.create_all()

# Start the app
flask run
```

Then open **http://127.0.0.1:5000** in your browser. 🎉

> Adjust file names (`app`, `create_app`) to match your project structure.

---

## 🗄️ Database Design

```mermaid
erDiagram
    USER ||--o{ POST : writes
    USER ||--o{ COMMENT : writes
    USER ||--o{ LIKE : gives
    USER ||--o{ NOTIFICATION : receives
    POST ||--o{ COMMENT : has
    POST ||--o{ LIKE : receives
    COMMENT ||--o{ COMMENT : "has replies"

    USER {
        int id PK
        string username
        string email
        string password_hash
        string profile_image
    }
    POST {
        int id PK
        string title
        text content
        string image_file
        datetime date_posted
        int user_id FK
    }
    COMMENT {
        int id PK
        text body
        int post_id FK
        int user_id FK
        int parent_id FK
    }
    LIKE {
        int id PK
        int user_id FK
        int post_id FK
    }
    NOTIFICATION {
        int id PK
        string message
        boolean is_read
        int user_id FK
    }
```

> The schema above is a simplified overview. Adjust it to match your actual models.

---

## 📂 Project Structure

```text
flaskblog/
├── assets/                  # README images
├── app/
│   ├── __init__.py
│   ├── models.py            # Database models
│   ├── routes.py            # Views and routes
│   ├── forms.py             # Forms and validation
│   ├── templates/           # Jinja2 HTML templates
│   └── static/
│       ├── css/
│       └── uploads/         # Uploaded images
├── requirements.txt
├── .env
└── README.md
```

> Update this to match your real folder layout.

---

## 🗺️ Roadmap

- [x] User authentication
- [x] Create, edit and delete posts
- [x] Image uploads
- [x] Likes, comments and replies
- [x] Notifications
- [ ] Follow other users
- [ ] Search and tags
- [ ] Email verification and password reset
- [ ] Rich text editor
- [ ] Deploy with Docker

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m "Add AmazingFeature"`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<div align="center">

### ⭐ If you like this project, please give it a star!

Made with ❤️ using Flask

</div>
