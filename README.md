## 📘 Frontend — React + Vite + Tailwind + Redux Toolkit

A modern and scalable frontend starter setup built using React, Vite, Tailwind CSS, Redux Toolkit, and React Router.
This project uses a clean folder structure and follows industry-standard development practices for building scalable web applications.

*🚀 Tech Stack*

- React 18
- Vite (Fast build tool)
- Tailwind CSS (Utility-first CSS)
- Redux Toolkit (State management)
- React Redux
- React Router DOM
- Axios (API requests)
- JavaScript (ES modules)

*📂 Folder Structure*
src/
  Components/        // Reusable UI components
  Store/             // Redux store configuration
  Styles/            // Global styles (Tailwind)
  Utils/             // Axios instance & helper utilities
  App.jsx            // Root application component
  main.jsx           // Application entry point

*⚙️ Getting Started*
1️⃣ Clone the repository
git clone https://github.com/rajsunmukhani/CORS-adv.git
cd todo-CORS-adv

2️⃣ Install dependencies
npm install

3️⃣ Start development server
npm run dev

4️⃣ Build for production
npm run build

*🎨 Tailwind CSS Setup*

Tailwind is configured using Vite’s modern setup.
Global styles are located in:

src/Styles/global.css

*🧰 Redux Toolkit Setup*

The store is located at:

src/Store/store.js

Current setup:

Empty reducers object (slices will be added later)
Wrapped in <Provider> inside main.jsx

*🌐 Axios Instance*

A preconfigured Axios instance is located at:

src/Utils/axiosInstance.js


*🧭 Routing*

Routing is enabled using React Router:

<BrowserRouter> wraps the entire app

Routing placeholders will be added as pages are to be created

*📌 Environment Variables*

Create a .env file at the root:

TODO_API_BASE_URL=https://your-api-url.com

*🛠 Future Improvements*

Add Redux slices
Add authentication system
Add protected/private routes
Add pages & routing
Add reusable components
Add API integration using Axios instance

*🤝 Contributing*

Feel free to open issues or submit pull requests.
Project structure is beginner-friendly and scalable.