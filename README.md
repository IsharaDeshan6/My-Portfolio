# My-Portfolio 🚀

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6.svg?style=for-the-badge&logo=typescript&logoColor=white)]()
[![Next.js](https://img.shields.io/badge/Next.js-000000.svg?style=for-the-badge&logo=nextdotjs&logoColor=white)]()
[![React](https://img.shields.io/badge/React-61DAFB.svg?style=for-the-badge&logo=react&logoColor=black)]()
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)]()

Welcome to My-Portfolio! This project is a modern and minimal portfolio website built with Next.js and TypeScript, showcasing skills, projects, and experience. 🎨


## Table of Contents 🧭

- [Description](#description)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)
- [Important Links](#important-links)
- [Footer](#footer)

## Description 📝

This portfolio project is designed to showcase Ishara Deshan's skills and experience as a Next.js developer. It includes sections for an introduction (Hero), about me (Grid), recent projects, client testimonials, work experience, and contact information. The website utilizes modern UI/UX practices and is built using a combination of React, Next.js, Tailwind CSS, and Framer Motion for smooth animations and transitions. The portfolio also integrates Sentry for error monitoring.

## Features ✨

- **Interactive Hero Section**: Engaging introduction with animated text and spotlights. 🦸
- **About Me Grid**: A dynamic grid layout showcasing key aspects and skills. ℹ️
- **Project Showcase**: A selection of recent projects with links to live sites. 💼
- **Client Testimonials**: Kind words from satisfied clients displayed in an animated carousel. 🗣️
- **Work Experience Timeline**: A timeline of past experiences with descriptions. 📅
- **Contact Section**: A call to action with contact information and social media links. ✉️
- **Theme Provider**: Implements dark and light themes using Next Themes. 🌙☀️
- **Error Monitoring**: Integrated with Sentry for capturing and monitoring errors. 🚨
- **Animated Components**: Utilizes Framer Motion and Tailwind CSS Animate for smooth UI transitions. 🎞️
- **3D Globe Integration**: Integrates a 3D globe using Three.js to visualize connections and locations. 🌐

## Tech Stack 💻

- **Frontend Framework**: [Next.js](https://nextjs.org/) - React framework for building performant web applications. ⚛️
- **UI Library**: [React](https://react.dev/) - A JavaScript library for building user interfaces. 📘
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) - A utility-first CSS framework for rapid UI development. 🎨
- **Animation**: [Framer Motion](https://www.framer.com/motion/) - A production-ready motion library for React.
- **3D Graphics**: [Three.js](https://threejs.org/) - A JavaScript library and API used to create and display animated 3D computer graphics in a web browser.
- **Globe Visualization**: [three-globe](https://github.com/vasturiano/three-globe) - A component for creating spherical globes in Three.js.
- **Type Checking**: [TypeScript](https://www.typescriptlang.org/) - Adds static typing to JavaScript for improved code quality. ✅
- **Runtime Environment**: [Node.js](https://nodejs.org/en) - JavaScript runtime environment.
- **Linting**: [ESLint](https://eslint.org/) - For identifying and reporting on patterns found in ECMAScript/JavaScript code.
- **JavaScript animation library**: Building a custom JS Animation library

## Installation ⚙️

Follow these steps to get the project up and running on your local machine:

1.  **Clone the repository:**

   ```bash
   git clone https://github.com/IsharaDeshan6/My-Portfolio.git
   cd My-Portfolio
   ```

2.  **Install dependencies:**

   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3.  **Set up environment variables:**

    *   Create a `.env.local` file in the root directory.
    *   Add your Sentry DSN (Data Source Name) to the `.env.local` file:

        ```
        SENTRY_DSN=your_sentry_dsn_here
        ```

        *Note: You can obtain a Sentry DSN by creating a project on [Sentry](https://sentry.io/).* 


## Usage 🚀

1.  **Start the development server:**

   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   ```

2.  **Open your browser and navigate to `http://localhost:3000`** to view the portfolio.

### Building and Deploying

1.  **Build the project for production:**

   ```bash
   npm run build
   # or
   yarn build
   # or
   pnpm build
   ```

2.  **Start the production server:**

   ```bash
   npm start
   # or
   yarn start
   # or
   pnpm start
   ```

3.  **Deploy to Vercel:**

   This project is configured for easy deployment to Vercel. You can deploy with the following command:

   ```bash
   npm run deploy
   # or
   yarn deploy
   # or
   pnpm deploy
   ```

   Or, you can import your project on [Vercel](https://vercel.com) and deploy it from there.

## How to use 💡

This project serves as a personal portfolio website, showcasing the developer's skills, projects, and experience. Visitors can explore the different sections of the website to learn more about the developer's background, see examples of their work, and get in touch for potential collaborations.

## Project Structure 📂

Here's a breakdown of the project structure:

```
My-Portfolio/
├── .eslintrc.json
├── .idea/
│   ├── inspectionProfiles/
│   │   └── Project_Default.xml
│   ├── material_theme_project_new.xml
│   ├── modules.xml
│   ├── portfolio-main.iml
│   └── vcs.xml
├── app/
│   ├── api/
│   │   └── sentry-example-api/
│   │       └── route.js
│   ├── global-error.jsx
│   ├── globals.css
│   ├── layout.tsx
│   ├── page.tsx
│   ├── provider.tsx
│   └── sentry-example-page/
│       └── page.jsx
├── components.json
├── components/
│   ├── Approach.tsx
│   ├── Clients.tsx
│   ├── Experience.tsx
│   ├── Footer.tsx
│   ├── Grid.tsx
│   ├── Hero.tsx
│   ├── MagicButton.tsx
│   ├── RecentProjects.tsx
│   └── ui/
│       ├── BentoGrid.tsx
│       ├── CanvasRevealEffect.tsx
│       ├── FloatingNavbar.tsx
│       ├── Globe.tsx
│       ├── GradientBg.tsx
│       ├── GridGlobe.tsx
│       ├── HoverBorder.tsx
│       ├── InfiniteCards.tsx
│       ├── LayoutGrid.tsx
│       ├── MovingBorders.tsx
│       ├── Pin.tsx
│       ├── Spotlight.tsx
│       └── TextGenerateEffect.tsx
├── data/
│   ├── confetti.json
│   ├── globe.json
│   └── index.ts
├── lib/
│   └── utils.ts
├── next.config.mjs
├── package.json
├── postcss.config.js
├── README.md
├── sentry.client.config.ts
├── sentry.edge.config.ts
├── sentry.server.config.ts
├── tailwind.config.ts
└── tsconfig.json
```

Key files and directories:

-   `package.json`: Contains project dependencies and scripts.
-   `tsconfig.json`: TypeScript configuration file.
-   `next.config.js`: Next.js configuration file.
-   `app/`: Contains the main application code, including pages, layouts, and API routes.
-   `components/`: Contains reusable React components.
-   `data/`: Contains static data used in the project, such as navigation items, grid items, project details, and testimonials.

## Contributing 🤝

Contributions are welcome! Here are the steps to contribute:

1.  Fork the repository.
2.  Create a new branch with a descriptive name.
3.  Make your changes and test them thoroughly.
4.  Commit your changes with a clear and concise message.
5.  Push your branch to your forked repository.
6.  Submit a pull request to the main repository.

## License 📝

This project has no license.

## Important Links 🔗

- **Repository Link**: [My-Portfolio](https://github.com/IsharaDeshan6/My-Portfolio)
- **Developer's LinkedIn**: [Ishara Deshan](https://www.linkedin.com/in/ishara-deshan-2ba682274/)
- **Developer's Twitter**: [F2K10082657](https://x.com/F2K10082657)
- **Developer's Github**: [IsharaDeshan6](https://github.com/IsharaDeshan6)

## Footer 🦶

```html
<footer className="w-full pt-20 pb-10" id="contact">
   <p className="md:text-base text-sm md:font-normal font-light">
   Copyright © 2024 Ishara Deshan
   </p>
</footer>
```


--- 

Made with ❤️ by [IsharaDeshan6](https://github.com/IsharaDeshan6). Feel free to fork, star and open issues. 


---
