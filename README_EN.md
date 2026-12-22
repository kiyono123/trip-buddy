# Trip Buddy · 旅行搭子

[简体中文](README.md) | [English](README_EN.md)

[Play Online](https://kiyono123.github.io/trip-buddy/)

A zero-dependency, offline-first single-file travel companion. Hand-drawn style: itinerary, AA expense splitting, food discovery, and check-ins all packed into one HTML file. No sign-up, no internet required, no data uploaded.

## Screenshots

| Itinerary | Expenses |
| :---: | :---: |
| ![Itinerary](screenshot-plan.png) | ![Expenses](screenshot-expenses.png) |

## Features

- **🗺️ Itinerary**: Plan attractions, transport, and restaurants day by day, automatically linked into a route, with credit for who suggested each idea; includes a route map and one-click copy to share the plan in a group chat.
- **💰 Expenses**: Record who paid and how many people split it; automatically works out what each person owes and who should transfer to whom.
- **🍜 Food**: Filter by taste and budget, then add picks straight into the itinerary.
- **📸 Check-ins**: Tick off places as you go; they compile into a list and a shareable poster.
- **🙈 Hide Money**: Tap 🙈 at the top right to hide all amounts and progress bars; tap 💰 to bring them back. Your data stays intact.
- **✏️ Trip Settings**: "Edit this trip" changes members or budget while keeping content; "Start a new trip" clears the itinerary, expenses, and food picks (changing the city name also starts fresh).
- **🌐 Five Languages**: Chinese / English / Korean / Japanese / Spanish.
- **⤢ Fullscreen**: Tap ⤢ on mobile to enlarge the phone view; press Esc to exit.

## Three Steps

1. **Set up the trip**: Enter city, duration, budget, and companions. Once saved, all four pages are ready to fill in; changing city starts a new ledger.
2. **Fill it together**: Add places and restaurants, log expenses, and pick who paid and who splits.
3. **Settle and share**: Generate a poster or review the total ledger for transfers; tap 🙈 when you'd rather not see money.

## Run Locally

Download `index.html` and open it directly in a modern browser. It works fully offline.

## Data & Privacy

- All itineraries, expenses, and settings are stored in your browser's `localStorage` — nothing is sent to any server, and no account is needed.
- Switching browsers or devices, or clearing cache, will lose the data; use "Copy Itinerary" or a poster to back up important details.
- This version is single-device only, without real-time multiplayer sync; share the poster or ledger in your group chat after settling up.
