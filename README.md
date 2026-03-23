# Vue.js Blog Application

A modern, responsive blog application built with **Vue 3** and **Bootstrap 5**. This project features a full authentication flow, user dashboard, content management, and real-time search capabilities.

## 🚀 Features

- **Authentication**: Secure Login and Signup modals with real-time password validation.
- **Home Feed**: Interactive post cards with likes, comments, hashtags, and relative timestamps.
- **User Dashboard**: A personalized space for users to manage their blog, view stats, and recent activities.
- **Content Creation**: Dedicated pages to easily add new posts and categories.
- **Real-time Search**: Instant post filtering by title/caption (triggers after 2 characters).
- **Responsive Design**: Fully optimized for both desktop and mobile viewing.

## 🛠️ Tech Stack

- **Framework**: Vue.js 3 (Composition API)
- **Styling**: Bootstrap 5 + Custom CSS
- **Icons**: Emoji-based (for simplicity and speed)

## 📊 Database ER Model (Proposed)

Below is the proposed database structure for the system, illustrating the relationships between users, posts, categories, comments, and likes.

```mermaid
erDiagram
    USER ||--o{ POST : "publishes"
    USER ||--o{ COMMENT : "writes"
    USER ||--o{ LIKE : "gives"
    POST ||--o{ COMMENT : "has"
    POST ||--o{ LIKE : "receives"
    CATEGORY ||--o{ POST : "contains"

    USER {
        int id PK
        string full_name
        string username
        string email
        string phone
        string address
        string password
        datetime created_at
    }

    POST {
        int id PK
        string title
        string caption
        string image_url
        int user_id FK
        int category_id FK
        datetime created_at
    }

    CATEGORY {
        int id PK
        string name
        string description
        datetime created_at
    }

    COMMENT {
        int id PK
        string text
        int user_id FK
        int post_id FK
        datetime created_at
    }

    LIKE {
        int user_id FK
        int post_id FK
        datetime created_at
    }
```

## 🏁 Getting Started

### Prerequisites
- Node.js (v16+)
- npm or yarn

### Installation
1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```

## 📝 License
This project is for educational purposes. Feel free to use and modify it!
