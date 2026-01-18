<div align="center">
  <br />
    <img src="https://github.com/user-attachments/assets/ab600f24-f4d9-4cef-8f1e-3fd9194afb30" alt="Project Banner">
  <br />

  <div>
    <img src="https://img.shields.io/badge/-React_JS-black?style=for-the-badge&logoColor=white&logo=react&color=61DAFB" alt="react.js" />
    <img src="https://img.shields.io/badge/-GSAP-black?style=for-the-badge&logoColor=white&logo=greensock&color=88CE02" alt="greensock" />
    <img src="https://img.shields.io/badge/-Tailwind_CSS-black?style=for-the-badge&logoColor=white&logo=tailwindcss&color=06B6D4" alt="tailwindcss" />
  </div>

  <h3 align="center">Award-Winning Animated Website</h3>

  <p align="center">
    A visually rich and interactive website built using React, GSAP, and Tailwind CSS.
  </p>
</div>

---

## 📋 Table of Contents

1. Introduction  
2. Tech Stack  
3. Features  
4. Quick Start  
5. Snippets  
6. Assets  

---

## ⚠️ Disclaimer

This project is built for **educational and demonstration purposes only**.  
Replace assets and fonts before using commercially.

---

## 🤖 Introduction

A luxury-style animated website inspired by modern Awwwards-level UI/UX.

This project demonstrates:

- Scroll-triggered GSAP animations
- Clip-path geometric transitions
- Interactive 3D hover effects
- Video-driven storytelling
- Fully responsive design

---

## ⚙️ Tech Stack

- React.js  
- GSAP  
- Tailwind CSS  

---

## 🔋 Features

- Scroll-Based Animations  
- Clip-Path Transitions  
- 3D Hover Effects  
- Video Storytelling  
- Smooth UI/UX  
- Fully Responsive  

---

## 🤸 Quick Start

### Prerequisites

- Git  
- Node.js  
- npm  

### Clone

```bash
git clone <your-repo-url>
cd award-winning-website
```

### Install

```bash
npm install
```

### Run

```bash
npm run dev
```

Visit:

```
http://localhost:5173
```

---

## 🕸️ Snippets

### index.css

```css
/* Keep your CSS file content here */
```

---

### components/RoundedCorners.jsx

```js
import React from 'react'

const RoundedCorners = () => {
  return (
    <svg className="invisible absolute size-0" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <filter id="flt_tag">
          <feGaussianBlur in="SourceGraphic" stdDeviation="8" result="blur" />
          <feColorMatrix in="blur" mode="matrix" values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 19 -9" result="flt_tag" />
          <feComposite in="SourceGraphic" in2="flt_tag" operator="atop" />
        </filter>
      </defs>
    </svg>
  )
}

export default RoundedCorners
```

---

## 🔗 Assets

Assets are stored locally in the project.  
Replace with your own for public or commercial usage.

---

## 🚀 About

This project highlights modern animation, frontend architecture, and responsive design for premium UI experiences.

