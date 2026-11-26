# 🎓 UniRewards
### A Gamified Rewards & Cashback Platform for Students

> ⚠️ **DISCLAIMER:** This is a **personal learning and portfolio project**. It is a **UI/UX-focused rewards platform concept** built for educational and demonstration purposes. It is **NOT** a real financial product. All rewards, cashback amounts, KYC documents, and transactions are simulated and stored only in your browser's `localStorage`. No real money changes hands, and no data is transmitted to any server.

A modern, gamified rewards web platform for students, built with HTML, Tailwind CSS, Vanilla JS, and GSAP. It features a multi-step onboarding flow, OTP verification, KYC document upload, interactive scratch cards, a sticker collection album, challenge joining, and a personal rewards history — all wrapped in a dark navy + gold design system and animated with GSAP + ScrollTrigger.

![Version](https://img.shields.io/badge/Version-1.0.0-001E82)
![Status](https://img.shields.io/badge/Status-Portfolio%20Project-F4B400)
![Responsive](https://img.shields.io/badge/Responsive-Desktop%20%26%20Mobile-2D6A4F)

---

## 🔗 Links

- **Live Demo:** [unirewards.netlify.app](https://unirewards.netlify.app)
- **Source Code:** [github.com/Ashish22Gupta/UniRewards](https://github.com/Ashish22Gupta/UniRewards)

---

## ✨ Implemented Features

### 🔐 Authentication & Onboarding
- **Multi-Step Registration Form** — Progressive flow with per-step validation, animated progress fill, and a "Step X of Y" label.
- **OTP Verification** — Auto-advancing 6-digit OTP inputs with paste support, backspace navigation, and 60-second resend timer.
- **Hero Signup Form** — A compact one-field email form on the hero that redirects to the dashboard on submit.

### 🪪 KYC Verification
- **Document Upload Zones** — Drag-and-drop or click-to-upload for Aadhar (front), Aadhar (back), and PAN.
- **File Validation** — Restricts to JPG/PNG/PDF under 5MB, with shake animation + toast on invalid.
- **KYC Progress Pill** — "X of 3 documents uploaded" indicator that updates live.
- **Verification Status Badges** — Email, Phone, and Age are pre-verified; KYC shows Pending/Verified based on submission.
- **Persistent State** — `localStorage.getItem('kycSubmitted')` restores the KYC status across page reloads.

### 🎁 Rewards & Challenges
- **Challenge Cards** — Browse available challenges with join buttons that toggle between "Join" and "✓ Joined" with color change (blue → green).
- **Reward Claim Flow** — Claim buttons save to `localStorage` and open a congratulations modal.
- **My Rewards Page** — A dedicated page that reads `claimedRewards` from `localStorage` and renders a reverse-chronological list of claimed items with date, status badge, and GSAP stagger animation.
- **Empty State** — When no rewards are claimed, an empty-state illustration prompts the user to browse rewards.

### 🎟️ Interactive Scratch Cards
- **HTML5 Canvas Scratch Mechanics** — A metallic gradient cover (with diagonal shimmer stripes and a "front_hand" Material icon) that reveals the prize underneath.
- **Smooth Reveal** — Radial-gradient eraser with `destination-out` composite mode for natural scratch feel.
- **Progress Detection** — Scans the canvas `ImageData` and auto-reveals the prize at 55% scratched.
- **Prize Persistence** — Rewards claimed from scratch cards are stored in `localStorage` under `claimedRewards`.
- **Touch + Mouse Support** — Works with both `mousedown/mousemove/mouseup` and `touchstart/touchmove/touchend`.

### ⭐ Sticker Album
- **Collectible Sticker Cards** — Upload-a-photo flow that replaces placeholder art with the user's image via `URL.createObjectURL`.
- **Rarity System** — Five rarity tiers (`common` → `rare` → `epic` → `legendary` → `mythic`) with distinct border colors and glow shadows.
- **Holographic Reveal** — Collected cards play a `holoReveal` animation with blur + brightness + rotation.
- **Sparkle Burst** — Randomized emoji sparkles animate outward from the card center.
- **Live Progress** — Sticker count and progress bar update via `updateStickerCount()`.

### 🎨 Visual Design System
- **Navy + Gold Palette** — `--primary-blue: #001e82`, `--gold: #eaa221`, with `--green: #79b619` and `--red: #b31602` for status.
- **Glassmorphism** — `.glass` utility with `backdrop-filter: blur(20px)` on the navbar and sidebar.
- **Gradient Buttons** — `.btn-primary` (blue), `.btn-hero` (gold with shine sweep), and `.btn-secondary` (outline).
- **Custom Scrollbar** — 4px navy thumb in the sidebar.
- **Holographic Stage** — A grid-lined dark backdrop (`.holo-stage`) with floating orbs and a radial grid mask.

### 🎬 GSAP + ScrollTrigger Animations
- **Hero Entrance** — Staggered fade-in of `.hero-content > *` and slide-in of `.form-card`.
- **Scroll Reveals** — Cards, testimonials, stickers, and scratch cards fade up as they enter the viewport.
- **Counter Count-Up** — `[data-count]` elements count from 0 to their target value with locale formatting.
- **3D Tilt on Hover** — `.reward-card` and `.testimonial-card` rotate based on mouse position.
- **Performance Safeguard** — `clearProps: 'all'` after each animation prevents memory leaks.

### 🔔 Toast Notification System
- **Global `showToast()`** — Four variants (success, error, warning, info) with matching colors and Material icon.
- **Custom Icon Support** — `showToast('...', 'success', 3000, 'celebration')` overrides the default icon.
- **Stackable + Auto-Dismiss** — Multiple toasts stack in the top-right and self-remove after 3.5s.

### 📱 Fully Responsive Design
- **Desktop (≥1200px):** Full 3-column grids, 280px fixed sidebar.
- **Tablet (768–1199px):** 2-column grids, sidebar overlays as a drawer.
- **Mobile (<768px):** Single-column layout, full-width sidebar, reduced hero padding.
- **Ultra-small (<480px):** Tighter OTP input sizing, compact reward cards.

### ♿ Accessibility & UX Details
- **`prefers-reduced-motion`** — Respects users who prefer reduced motion; animations shortened to `0.01ms`.
- **Keyboard Escape** — Pressing `Esc` closes any open modal or sidebar.
- **Focus Indicators** — Custom `:focus` rings on inputs and buttons.
- **Smooth Scroll** — Native `scroll-behavior: smooth` with `scroll-padding-top` matching the sticky navbar.

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| **Markup** | HTML5 (semantic, multi-page) |
| **Styling** | Tailwind CSS (CDN) + custom SCSS compiled to CSS |
| **Scripting** | Vanilla JavaScript (ES6+) |
| **Animation** | GSAP 3 + ScrollTrigger |
| **Icons** | Bootstrap Icons + Material Symbols |
| **Fonts** | Inter, York Grot |
| **Storage** | `localStorage` (KYC status, claimed rewards, sticker state) |
| **API** | HTML5 Canvas API (scratch cards), FileReader (image previews) |
| **Hosting** | Netlify |

---

## 📁 Project Structure

```text
UniRewards/
├── index.html                    # Landing / Hero + Registration
├── rewards.html                  # Main dashboard
├── my-rewards.html               # Claimed rewards history
├── scratch-cards.html            # Interactive canvas scratch cards
├── stickers.html                 # Sticker collection album
├── profile.html                  # Profile + KYC upload
├── help.html                     # Help Center
├── faq.html                      # FAQ
├── terms.html                    # Terms & Conditions
├── privacy.html                  # Privacy Policy
├── contact.html                  # Contact form
│
├── src/
│   ├── css/
│   │   └── style.css             # Compiled SCSS with design tokens
│   ├── scss/
│   │   └── style.scss            # Source SCSS (design tokens, animations)
│   ├── js/
│   │   └── script.js             # App object with all init* functions
│   └── images/
│       ├── logo.png
│       └── ...                   # Reward images, sticker art
│
└── README.md
