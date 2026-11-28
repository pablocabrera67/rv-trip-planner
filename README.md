# RoadReady — RV Trip Planner

A responsive, browser-based RV trip planner created for the **Pablo Cabrera** brand.

## Features
- Add trip name, dates, starting location, RV type, and trip notes
- Add route stops with location, stop type, miles from previous stop, nights, and notes
- Automatically calculate total planned miles and an estimated fuel cost
- Pre-trip checklist
- Save the trip in the current browser using `localStorage`
- Export a trip backup as JSON
- Print a trip summary
- Generate multi-stop Apple Maps and Google Maps directions links
- Generate individual Google Maps links for each route leg
- Mobile-friendly layout

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a web browser.

No build tools, frameworks, API keys, or server are required.

## Publish with GitHub Pages
1. Create a new GitHub repository named `rv-trip-planner`.
2. Upload `index.html` and `README.md` to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. After GitHub Pages finishes publishing, use the website URL shown in the Pages settings.

## Important notes
- Trip data is stored locally in the browser on the device being used. It is not synced between devices.
- Export the JSON backup to keep a copy or transfer a trip.
- Mileage and fuel costs are estimates entered by the user; this project does not calculate live routes or provide turn-by-turn navigation.
- Apple Maps multi-stop links use Apple's unified Maps URLs (iOS 18.4/macOS 15.4 and later for the newer unified URL format). Google Maps links use its cross-platform Maps URLs; Google supports up to 3 waypoints on mobile browsers and up to 9 on other platforms.
- Standard consumer map apps may not account for RV height, weight, length, propane, or other vehicle restrictions. Verify every route for your specific RV before driving.
- Always verify campground reservations, road restrictions, weather, and RV route suitability before traveling.

## Brand
**Pablo Cabrera — Travel • Tech • Reviews • More**
