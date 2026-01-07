# 📰 News Application (React)

## 📌 Project Overview
The News Application is a responsive web application built using React.js that fetches and displays the latest news articles based on selected categories. The application dynamically updates content using an external news API and presents news in a clean, card-based layout.

This project demonstrates the use of React hooks, API integration, and component-based architecture.

---

## 🚀 Features
- 🔄 Fetches real-time news using NewsAPI
- 🗂 Category-based news filtering (General, Technology, Sports, Health, Science)
- 📰 Displays news articles in a responsive grid layout
- 🔗 Clickable news cards open full articles in a new browser tab
- 🖼 Fallback image and description handling
- ⚡ Dynamic UI updates using React state and effects

---

## 🛠 Tech Stack
- Frontend: React.js, JavaScript, HTML, CSS
- API: NewsAPI
- Concepts Used:
  - React Hooks (useState, useEffect)
  - Props and component reusability
  - Conditional rendering
  - Fetch API

---

## 📂 Project Structure
src/
│── components/
│ ├── News.js
│ ├── NewsItem.js
│
│── App.js
│── App.css
│── index.js



---

## ⚙️ How It Works
1. The application stores the selected news category in state.
2. When the category changes, useEffect triggers an API call.
3. The fetched news articles are stored in state.
4. Articles are rendered dynamically using the NewsItem component.
5. Clicking on a news card opens the full article in a new browser tab.

---

## ▶️ How to Run the Project
```bash
npm install
npm start

📈 Learning Outcomes

Learned how to integrate third-party APIs in React

Gained experience with React hooks and state management

Built reusable and modular UI components

Improved understanding of asynchronous data handling

👩‍💻 Author

LIMITHA D
Prefinal-year student | React & JavaScript Developer

📄 License
This project is created for educational purposes.
