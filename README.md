# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installati# M Store – Fashion E-commerce Platform

**M Store** is a modern fashion e-commerce platform designed to provide customers with an elegant and intuitive online shopping experience.

The platform will initially target the Colombian market, offering clothing and accessories for men and women, with prices displayed in Colombian Pesos (COP).

This project is being developed as a real-world e-commerce application, with the goal of eventually launching it as an online store.

## Project Goals

- Develop a modern and responsive e-commerce interface.
- Provide an intuitive product browsing and shopping experience.
- Implement secure customer authentication.
- Manage products, inventory, and customer orders.
- Integrate secure online payment processing.
- Deploy the application to a production hosting environment.

## Technologies

### Frontend
- React
- JavaScript (ES6+)
- Vite
- Bootstrap 5
- React Router
- Lucide React

### Backend (Planned)
- Java
- Javalin
- MyBatis

### Database (Planned)
- MySQL

## Project Structure

The project follows a modular structure to keep components organized, reusable, and easy to maintain as the application grows.

m-store/
│
├── public/
│
├── src/
│   │
│   ├── assets/
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Header.jsx
│   │   │   ├── Footer.jsx
│   │   │   └── Navigation.jsx
│   │   │
│   │   └── common/
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Products.jsx
│   │   └── NotFound.jsx
│   │
│   ├── data/
│   │
│   ├── context/
│   │
│   ├── styles/
│   │   └── global.css
│   │
│   ├── App.jsx
│   └── main.jsx
│
├── .env.example
├── .gitignore
├── index.html
├── package.json
└── README.md

### Folder Responsibilities

| Directory / File | Responsibility |
|---|---|
| `public/` | Static files served directly by Vite. |
| `assets/` | Images, icons, and other application assets. |
| `components/layout/` | Shared layout components such as Header and Footer. |
| `components/common/` | Reusable UI components. |
| `pages/` | Main application pages. |
| `data/` | Mock data and temporary product information. |
| `context/` | Global application state management. |
| `styles/` | Global CSS and design system styles. |
| `App.jsx` | Main application component and route configuration. |
| `main.jsx` | React application entry point. |
| `.env.example` | Example environment configuration variables. |

**Note:** This structure represents the planned frontend architecture. Additional directories and files will be introduced as development progresses.

### Development Tools
- Git
- GitHub
- VS Code
- npm

## Planned Features

- Responsive homepage and navigation.
- Product catalog and product details.
- Product search and filtering.
- Shopping cart management.
- Customer registration and authentication.
- Checkout and payment processing.
- Customer order history.
- Administrative dashboard.
- Product and inventory management.

## Getting Started

### Prerequisites

- Node.js
- npm
- Git

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/m-store.git
   ```

2. Navigate to the project directory:

   ```bash
   cd m-store
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL provided by Vite in your browser.


## Project Status

**Currently in development – Sprint 1: Project Foundation.**

## Future Deployment

M Store is intended to be deployed as a production-ready e-commerce application, with a hosted frontend, backend API, and database.

## License

To be determined.on).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and Oxlint's TypeScript related rules in your project.
