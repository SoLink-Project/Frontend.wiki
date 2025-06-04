# 📦 Components

Project structure:

Frontend/
├── public
├── src/
│   ├── assets
│   ├── components/
│   │   ├── **Counter.tsx**
│   │   ├── **Footer.tsx**
│   │   ├── **Hero.tsx**
│   │   └── **Navbar.tsx**
│   ├── App.tsx          // Contains the router
│   ├── **banner.tsx**
│   ├── index.css
│   ├── **index.tsx**
│   ├── **main.tsx**
│   ├── **policy.tsx**
│   ├── **terms.tsx**
│   └── vite-env.d.ts
├── .env                // Your environment variables
├── .htaccess
└── package.json

## 🛣️ Routes

The application has **four primary routes** that serve the entire frontend.

```tsx
<Router>
  <Routes>
    <Route path="/terms" element={<Terms />} />
    <Route path="/policy" element={<Policy />} />
    <Route path="/" element={<Index />} />
    <Route path="/:dynamicLink" element={<Banner />} />
  </Routes>
</Router>;
```

- `/terms`: Navigates the user to the terms of service. This is a legal agreement uploaded to ensure compliance for the project and live server.
- `/policy`: Similar to `/terms`, this page presents the privacy policy relevant to the application.
- `/`: The homepage.
- `/:dynamicLink`: This route handles all generated short links. `dynamicLink` is the placeholder for the unique or random link string.

## ⚙️How Preline Works

To ensure full functionality of Preline (dropdowns, modals, etc.), you need to add the following snippet:

```tsx
import { HSStaticMethods } from "preline";

HSStaticMethods.autoInit();

  const observer = new MutationObserver((mutationsList) => {
    for (const _ of mutationsList) {
      HSStaticMethods.autoInit();
    }
  });

  observer.observe(document.body, {
    attributes: true,
    subtree: true,
    childList: true,
    characterData: true,
  });
```

This enables user interactions like opening dropdowns or modals. Without this, Preline components won't work as expected.

## 🔌 Connecting to the Backend Server

The backend provides data to the frontend. To connect, use the following fetch method.

Assuming you've already defined the backend domain in the `.env` file, the example below demonstrates how to send a POST request and handle the response: