# ANKH Marketing Solutions (عنخ للحلول التسويقية)
## World-Class Bilingual Luxury Agency Website

This repository contains the complete, production-ready source code for the premium bilingual marketing agency website of **ANKH Marketing Solutions**. It has been designed with sleek dark/light color schemes, fluid Framer Motion animations, structured Arabic/English layout directives, and high-conversion assets.

---

## 🚀 Key Features

- **Dual-Language Layout (RTL & LTR)**: Native Arabic (Cairo) and English (Plus Jakarta Sans) font synchronization and document direction toggling.
- **Dynamic Theme System**: Sleek luxurious dark mode (default) and clean corporate light mode.
- **Background Video Hero**: Video asset integration in the hero frame with fallback filters.
- **High-Conversion Integrations**: Type-safe WhatsApp inquiries compiler, localized pricing cards, and interactive services grid.
- **World-Class Animations**: Staggered scroll reveals, floating 3D SVG ANKH loops, and floating overlays.
- **Enterprise SEO**: Structured Schema JSON-LD organization markup, `sitemap.xml`, and `robots.txt`.

---

## 📂 Project Architecture

```text
aunk/
├── public/
│   ├── 1780996435411.png                 # Light Theme Logo (Restore Here)
│   ├── 1780996439822.png                 # Dark Theme Logo (Restore Here)
│   ├── عاوزو_ثلاثي_الابعاد_وكمان_هيكو.mp4  # Background Hero Video (Restore Here)
│   ├── favicon.svg                       # Web favicon
│   ├── robots.txt                        # Search engine rules
│   ├── sitemap.xml                       # XML Sitemap
│   └── schema-markup.json                # Organization structured data
├── src/
│   ├── components/                       # Premium layout sections
│   │   ├── Blog.tsx
│   │   ├── Contact.tsx
│   │   ├── Footer.tsx
│   │   ├── Hero.tsx
│   │   ├── Industries.tsx
│   │   ├── Loader.tsx
│   │   ├── Logo.tsx
│   │   ├── Navbar.tsx
│   │   ├── Portfolio.tsx
│   │   ├── Pricing.tsx
│   │   ├── Process.tsx
│   │   └── WhyAnkh.tsx
│   ├── contexts/                         # React global states
│   │   ├── LanguageContext.tsx           # Bilingual handling & Copy
│   │   └── ThemeContext.tsx              # Dark/Light toggles
│   ├── App.tsx                           # Layout Assembly
│   ├── index.css                         # Design system CSS rules
│   └── main.tsx                          # App bootstrapping
├── package.json                          # Vite / npm dependencies
├── tailwind.config.js                    # Tailwind variables & typography
└── postcss.config.js                     # PostCSS config
```

---

## 🛠️ Restoring Your Custom Assets

During the project scaffolding, the directory was overwritten. To load your custom logos and video background, please copy your original files back into the **`public/`** folder:

1. **Light Mode Logo**: Copy `1780996435411.png` into `public/1780996435411.png`
2. **Dark Mode Logo**: Copy `1780996439822.png` into `public/1780996439822.png`
3. **Hero Video**: Copy `عاوزو_ثلاثي_الابعاد_وكمان_هيكو.mp4` into `public/عاوزو_ثلاثي_الابعاد_وكمان_هيكو.mp4`

*Note: If these files are not present, the website will automatically display a premium vector SVG ANKH logo and a luxury gold radial gradient background behind the hero overlay, keeping the site looking fully functional and complete!*

---

## 💻 Local Development

### 1. Install Dependencies
```bash
npm install
```

### 2. Run the Development Server
```bash
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your browser.

### 3. Verify TypeScript Compilation
```bash
npx tsc --noEmit
```

### 4. Build for Production
```bash
npm run build
```

---

## ☁️ Deploy to Vercel

This project is fully optimized for one-click deployment on **Vercel**:
1. Connect your GitHub repository containing this project.
2. Choose **Vite** as the framework preset (it will automatically detect Vercel's build command: `npm run build` and output folder: `dist`).
3. Click **Deploy**.
