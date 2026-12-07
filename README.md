# Prayer Time – Prayer Schedule App

A React application that displays daily Islamic prayer times for selected cities across Egypt. The app fetches prayer schedules and the Gregorian date from the AlAdhan API, allowing users to switch between cities and view the corresponding Fajr, Dhuhr, Asr, Maghrib, and Isha times.

Built with React and Vite, using React Hooks to manage application state and retrieve updated prayer schedules when the selected city changes.

## Features

### Prayer Times

- Display the five daily prayer times:
  - Fajr
  - Dhuhr
  - Asr
  - Maghrib
  - Isha
- Fetch prayer timings from the AlAdhan API
- Display the Gregorian date returned by the API
- Format prayer times from 24-hour to 12-hour format with AM/PM

---

### City Selection

- Select from a list of Egyptian cities
- Load prayer timings based on the selected city
- Update the displayed schedule when the city changes
- Default city is Cairo

---

### User Interface

- Arabic labels for prayer names and city selection
- Separate reusable component for displaying each prayer
- React state management using `useState`
- Fetch API data with `useEffect`

---

## Technologies

- React 19
- JavaScript (ES6+)
- Vite
- HTML5
- CSS3
- AlAdhan Prayer Times API
- React Hooks (`useState`, `useEffect`)
- ESLint

---

## API Integration

The application uses the AlAdhan API to retrieve prayer timings by city.

**Endpoint:**

```text
https://api.aladhan.com/v1/timingsByCity
```

**Query Parameters:**

| Parameter | Description |
| --------- | ----------- |
| `city` | Selected city |
| `country` | Country code/name (EG) |

The API response provides prayer timings and the Gregorian date used by the application.

---

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

1. Clone the repository:

```bash
git clone https://github.com/wagih-2001/prayer-time.git
```

2. Navigate to the project directory:

```bash
cd prayer-time
```

3. Install dependencies:

```bash
npm install
```

4. Start the development server:

```bash
npm run dev
```

5. Open the local URL shown in the terminal (Vite default: `http://localhost:5173`).

### Available Scripts

| Command | Description |
| ------- | ----------- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the app for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
| `npm run deploy` | Deploy the `dist` folder using gh-pages |

---

## Live Demo

[Open Prayer Time App](https://wagih-2001.github.io/prayer-time)

---

## Project Type

**Frontend – React Single Page Application**

This repository contains the frontend application. Prayer time data is retrieved from the external AlAdhan API; there is no custom backend or database in this project.

---

## Author

**Wagih Ahmed**

- GitHub: [wagih-2001](https://github.com/wagih-2001)
- LinkedIn: [Wagih Ahmed](https://www.linkedin.com/in/wagih-ahmed12/)
