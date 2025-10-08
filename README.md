# 🎯 Console-Based Social Network Application

## 📘 Project Description
This project is a **console-based social networking application** that simulates key features of popular social platforms using Object-Oriented Programming concepts.

Each **User** in the system:
- Has a unique ID and name  
- Can have up to **10 friends**  
- Can like up to **10 pages**

Each **Page**:
- Has a unique ID and title  
- Contains a list of posts (timeline)  
- Tracks total likes and users who liked it

Each **Post**:
- Has a unique ID, text/description, number of likes, and comments  
- Can have up to **10 comments**  
- Stores its shared date (e.g., 25th October 2017)

### 🧩 Activity Types
A post may contain an activity with a *type* and *value*:

| Type | Activity | Example Values |
|------|-----------|----------------|
| 1 | feeling | Happy / Sad / Excited |
| 2 | thinking about | Life / Future / Meaning of life |
| 3 | making | Money / Art / Memories |
| 4 | celebrating | Birthday / Halloween / Success |

> Other types like Eating, Travelling, Drinking, and Watching are **not supported**.

A **Memory** is a post that references an original post, and **comments** can be made by both users and pages.

---

## ⚙️ Required Functionality

### 👤 Set Current User
- Ask for a user ID and set them as the current user.

### 🏠 View Home of Current User
- Display posts from friends and liked pages shared in the last 24 hours.

### ❤️ Like a Post
- Like a post by ID (each post can be liked by up to 10 users).

### 👥 View Liked List
- Display all people or pages who liked a specific post.

### 💬 Comment on a Post
- Add a comment to a post by providing its ID and text.

### 🧾 View a Post
- Display the post content along with all its comments.

### 🕓 View User’s Timeline
- Display all posts shared by a specific user.

### 🤝 View Friend List
- Show the list of a user’s friends.

### 📄 View Page
- Display all posts of a given page.


