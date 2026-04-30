Morocco Road Trip Financial Blueprint (July 2026)

Overview

This project is a Single Page Application (SPA) designed to present a highly precise, itemized budget for a 7-day, 6-night road trip in Morocco. The itinerary is planned for two people in mid-July 2026, starting in Tangier and ending in Casablanca, covering approximately 2,200 km.

The application translates raw financial and logistical data into an interactive, user-friendly dashboard, allowing users to explore the costs associated with transportation, accommodation, activities, and dining.

Key Features

Interactive Currency Toggle: Instantly switch all displayed financial data between Moroccan Dirham (MAD) and British Pounds (GBP) using an estimated exchange rate (1 GBP ≈ 12.5 MAD).

Visual Expense Distribution: A dynamic, responsive Doughnut chart (powered by Chart.js) that visually breaks down the budget categories. Tooltips automatically adapt to the selected currency.

Route Timeline: A CSS-styled, non-SVG visual timeline detailing the geographical flow of the journey (Tangier ➡️ Chefchaouen ➡️ Marrakech ➡️ Essaouira ➡️ Taghazout ➡️ Casablanca).

Dynamic Itemized Breakdown: Expandable category cards that detail the exact, researched costs for specific items (e.g., highway tolls, hot air balloon flights, high-season Riad pricing).

Technical Stack

This is a purely frontend, zero-build-step application contained within a single file.

HTML5: Semantic structure and content layout.

Tailwind CSS (via CDN): Used for rapid, responsive UI styling, grid layouts, and typography. No custom CSS files are required.

Chart.js (via CDN): Utilized for rendering the interactive budget distribution chart using HTML5 <canvas>.

Vanilla JavaScript: Handles state management (currency selection), data injection, and Chart.js initialization/updates. No frontend frameworks (like React or Vue) are used.

Usage / Installation

Because this is a self-contained HTML file, there is no complex setup, npm installation, or build process required.

Clone or download the repository.

Double-click the Morocco_Budget_SPA.html file to open it in any modern web browser (Chrome, Firefox, Safari, Edge).

Ensure you have an active internet connection so the browser can fetch the Tailwind CSS and Chart.js libraries from their respective CDNs.

Data Parameters & Constraints

The data hardcoded into the application's JavaScript state reflects the following research constraints:

Timeframe: Mid-July 2026 (factors in high-season pricing for coastal areas).

Travelers: 2 Adults.

Duration: 7 Days, 6 Nights.

Vehicle: Automatic transmission (SUV/Sedan) with basic insurance.

Exclusions: International airfare and personal shopping are deliberately excluded from this blueprint.

Project Structure

All logic, styling, and markup are contained within the single HTML document to prioritize portability and ease of sharing.

<head>: Contains CDN links and custom CSS constraints (specifically for chart responsiveness and the timeline).

<body>: Contains the Tailwind-styled UI (Header, Hero, Chart, Timeline, Itemized List).

<script>: Contains the JSON-like data structure, UI rendering functions, currency formatting logic, and Chart.js configuration.