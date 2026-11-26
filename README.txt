THIRANEX INTERNSHIP TASK 4 — BLOG PLATFORM WITH COMMENTS
========================================================

FEATURES
- User registration and login (passwords are securely hashed)
- Create, view, edit and delete blog posts
- Add comments to posts
- SQLite database (created automatically)
- REST API endpoints for posts and comments
- Responsive interface

RUN ON WINDOWS (VS CODE)
1. Extract this ZIP file.
2. Open the extracted folder in VS Code.
3. Open Terminal > New Terminal.
4. (Recommended) Create a virtual environment:
      py -m venv venv
      venv\Scripts\activate
5. Install dependencies:
      py -m pip install -r requirements.txt
6. Start the app:
      py app.py
7. Open this address in your browser:
      http://127.0.0.1:5000

FIRST TEST
1. Click Sign up and create an account.
2. Log in.
3. Click Write a post and publish a post.
4. Open the post and add a comment.
5. Edit and delete your own post to test those features.
6. Register a second account in another browser/private window to test comments by another user.

REST API ENDPOINTS
GET    /api/posts
POST   /api/posts              JSON: {"title":"Title","content":"Text"}
GET    /api/posts/<id>
PUT    /api/posts/<id>         JSON: {"title":"New title","content":"New text"}
DELETE /api/posts/<id>
GET    /api/posts/<id>/comments
POST   /api/posts/<id>/comments JSON: {"content":"A comment"}

API POST/PUT/DELETE and comment creation require a logged-in browser session.
The app creates blog.db automatically in the project folder.

IMPORTANT
- Keep app.py running while you use the website.
- This is a local internship demo. Before public deployment, set a strong random
  Flask secret key, turn debug off, add CSRF protection and deploy with HTTPS.
- Do not upload blog.db if it contains real users' passwords or private content.
