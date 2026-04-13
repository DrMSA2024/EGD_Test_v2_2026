# Engineering Graphics and Design Lab - Sessional Test 2026

## 📌 Overview

A secure, mobile-friendly web-based exam question generator for the **Engineering Graphics and Design Lab** course at **Jamia Hamdard University**. This tool randomly generates question papers with attempt limiting, anti-tamper protection, dark mode, and activity logging.

### 🎯 Key Features

- **Student Information Collection** – Name, Roll Number, Enrollment Number, Class/Section
- **Intelligent Question Bank** – 40+ Q1 lettering questions + 30+ technical drawing questions (Involute, Scales, Conic Sections, Cycloid Curves)
- **Compulsory Q1** – Double-stroke Gothic lettering (35mm height)
- **Maximum 3 Attempts** – SessionStorage-based tracking, permanent lock after 3 generations
- **Anti-Tamper System** – MutationObserver prevents question modification via browser inspection
- **Screenshot Reminder** – Prompts students to capture proof of generated paper
- **Dark Mode Toggle** – Persistent user preference (localStorage)
- **Activity Logs** – Real-time attempt tracking and system events
- **Mobile Responsive** – Works seamlessly on smartphones and tablets

---

## 🚀 Installation & Usage

### Prerequisites
- Any modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server (optional – can run directly from file system)

### Setup Instructions

1. **Download all files** into a single folder:
   - `index.html`
   - `styles.css` (optional – styles are embedded in HTML)
   - `script.js` (optional – JavaScript is embedded in HTML)
   - Logo images: `Jamia-Hamdard-University_Logo.png` and `drmsa.png`

2. **Open `index.html`** in your web browser

3. **Fill student details** and click "Generate Question Paper"

4. **Take a screenshot** when prompted – this is your official question paper

5. **Maximum 3 generations** – after that, system locks permanently

### File Structure