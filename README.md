# Pineapple_Gif_tool
Created with CodeSandbox
🎉 Giffy – A GIF Management App

Giffy is a lightweight, frontend-based GIF board built with HTML, CSS (PicoCSS), and JavaScript.
It uses TaffyDB for client-side database storage, allowing you to add, view, and categorize GIFs with ratings and likes.

🚀 Features

✅ Add New GIFs with title, description, category, rating, and GIF URL.

📂 Category View – Browse GIFs by their assigned category.

⭐ Ratings – Add and filter GIFs based on ratings.

❤️ Likes System – Each GIF comes with a like counter.

🏆 Top GIFs by Category – View most popular GIFs within a category.

📊 Category Counts – See the number of GIFs under each category.

⏱️ Recent GIFs Section – Displays the latest added GIFs on the homepage.

🛠️ Tech Stack

Frontend: HTML5, CSS3, PicoCSS (minimal CSS framework)

Database: TaffyDB
 (in-browser JavaScript DB)

JavaScript: Vanilla JS for DOM handling & data management

📂 Project Structure
Giffy/
├── index.html           # Homepage (Recent GIFs + Category counts)
├── add-gif.html         # Form to add a new GIF
├── category.html        # Browse GIFs by category
├── rating.html          # (Future scope: Ratings-based view)
├── likes.html           # Popular GIFs by category
├── styles.css           # Custom styling
├── js/
│   └── global-taffy-sync.js   # Handles DB sync with TaffyDB

▶️ How to Run

Clone the repository:

git clone https://github.com/your-username/giffy.git
cd giffy


Open index.html in your browser.
(No server setup needed — runs entirely client-side)

📸 Screenshots (Optional)

🏠 Homepage – Category counts + recent GIFs

➕ Add GIF – Simple form for new GIFs

📂 Category View – Filtered GIFs display

🔮 Future Improvements

Add search functionality for GIFs.

Implement sorting (by likes or rating).

Add persistent storage with localStorage or backend.

Improve UI with animations for better UX.

🙌 Credits

PicoCSS
 – Minimal CSS framework

TaffyDB
 – In-browser database
