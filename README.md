# Module-7 Part 2-Assessment-2
World Time app
# World Clock (ITVarsity Assessment Module)

A simple web app that displays:

- **Local time** (updated every second)
- **Current time in multiple world cities/countries**
- **Country flags** next to each entry

---

## Features

- Real-time clock updates every second
- City list sorted alphabetically
- UTC-based time calculation using offsets
- Lightweight: built with plain HTML, CSS, and JavaScript

---

## Project Structure

```text
world clock/
├─ index.html
├─ style.css
└─ img/
   └─ (flag images used by the app)
```

---

## How to Run

1. Open the project folder in **Visual Studio Code**.
2. Ensure all referenced flag images exist in the `img` folder.
3. Open `index.html` in a browser.

### Optional (VS Code Live Server)

If you use Live Server:

1. Install the **Live Server** extension.
2. Right-click `index.html`.
3. Select **Open with Live Server**.

---

## Assessment Notes

This project demonstrates:

- DOM manipulation
- Array sorting with a custom comparator
- Date/time handling with UTC offsets
- Dynamic HTML table rendering
- Periodic updates via `setInterval`

---

## Known Limitations

- Uses fixed UTC offsets (does not account for daylight saving time changes per region).
- Some entries are countries and some are cities.
- Image file names must exactly match references in `index.html`.

---

## Author
Ty for

ITVarsity Assessment Submission
