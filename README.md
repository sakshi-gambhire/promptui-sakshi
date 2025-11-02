# 🤖 PromptUI – AI-Powered Component Generator

**PromptUI** is a smart tool that generates **ready-to-use frontend components** based on your descriptions. Powered by **Google’s Gemini API**, it simplifies UI development and helps developers quickly prototype and implement components in **HTML, CSS, Bootstrap, Tailwind, and JavaScript**.

---

## 🚀 Features

- ✨ Generate UI components by describing them in natural language
- 🤖 Powered by **Google Gemini API** for fast and accurate AI code generation
- 🎨 Supports HTML, CSS, Bootstrap, Tailwind, and JavaScript
- ⚡ Instant, clean, and reusable code snippets
- 🖌️ Customizable styling options (themes, colors, layouts)
- 📄 Provides well-structured, production-ready code

---

## 🛠️ Technology Stack

| Layer     | Technology                     |
| --------- | ------------------------------ |
| Frontend  | React                          |
| AI Engine | Google Gemini API              |
| Styling   | TailwindCSS, Styled Components |

---

## 💡 How It Works

1. **Describe the component** in simple words (e.g., “Create a black-themed login form with email & password inputs”).
2. **PromptUI sends your description to Gemini API**.
3. **AI generates the component code** instantly.
4. **Copy & paste** the component into your project.
5. **Customize further** if needed – styles, props, functionality.

---

## 📂 Project Structure

```
PromptUI/
│
├── src/
│   ├── components/      # Generated components
│   ├── pages/           # pages
│   └── App.jsx          # Main app entry
├── public/              # Static files
├── package.json         # Dependencies
└── README.md            # Project documentation
```

---

## ⚡ Installation & Usage

1. **Clone the repository**:

```bash
git clone https://github.com/sakshi-gambhire/PromptUI.git
```

2. **Navigate to project directory**:

```bash
cd PromptUI
```

3. **Install dependencies**:

```bash
npm install
```

4. **Configure Gemini API Key**:

- Create a `.env` file in the root directory
- Add your Gemini API key:

```
VITE_APP_GEMINI_API_KEY=your_api_key_here
```

5. **Run the development server**:

```bash
npm run dev
```

6. **Open in browser**:

```
http://localhost:3000
```

---
