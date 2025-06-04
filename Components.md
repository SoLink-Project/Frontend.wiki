# 📦 Components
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
```tsx
const handleSubmit = async (e: React.MouseEvent<HTMLButtonElement>) => {
        e.preventDefault();
        try {
            const response = await fetch(`${import.meta.env.VITE_DOMAIN}/api/genlink`, {
                method: "POST",
                headers: {
                    "Content-Type": "application/json"
                },
                body: JSON.stringify({
                    longLink: longLink,
                    customLink: customLink
                })
            })
            const data = await response.json();
            if (data != "") {
                setBackLink(data.link);
                copyToClipboard(`${import.meta.env.VITE_DOMAIN_SELF}/${data.link}`);
            }
        } catch (error) {
            setErrorMessage("Database error detected! Please contact the administrator at support@s0l1nk.xyz using the provided link.");
            console.error(error)
        }
```