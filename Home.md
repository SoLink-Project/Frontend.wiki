# Solink Frontend Wiki

The frontend is built using the **React** framework, and I used **TypeScript** for handling logic and API requests.

The design is styled with **Tailwind CSS**, enhanced by a third-party UI library called **Preline**.

## 🏁 Getting Started

Before you can run the frontend, you need to install the dependencies listed in `package.json`.

```bash
npm install
```

Once the installation is complete, you can try starting the app:

```bash
npm run dev
```

After that, the frontend will be available at:

👉 http://localhost:5173

❗You might see errors in the terminal or the browser DevTools at this point, because the **backend** is also required, along with a proper **`.env`** file.

### ⚙️ .env Structure

The frontend `.env` file should look like this:

```bash
VITE_DOMAIN=http://localhost:3000
VITE_DOMAIN_SELF=http://localhost:5173
```

🔍 Explanation of variables:
- `VITE_DOMAIN`: The URL where the backend server is running.
- `VITE_DOMAIN_SELF`: The URL of the frontend development server.
