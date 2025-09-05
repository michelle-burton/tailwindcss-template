# React + Vite + TailWindCSS

Used for old mac: 
npm install -D tailwindcss@3.4.17 postcss autoprefixer
npx tailwindcss init -p

tailwind.config.js
postcss.config.js

no vite config

add to index.css (Tailwind directives MUST be first)

@tailwind base;
@tailwind components;
@tailwind utilities;

import to main.jsx
import './index.css'
