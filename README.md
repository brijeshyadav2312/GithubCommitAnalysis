# GitHub Commit Analysis

A React analytics dashboard for visualizing GitHub user profiles, repository commit activity, and time-series data using **Highcharts**, **Material UI**, and **Redux**.

## Features

- **Profile & Repo Cards:** View GitHub profile summaries and repository cards (`Profile.js`, `Card.js`).
- **Interactive Charts:** Commit and activity visualizations powered by Highcharts (`ChartData.js`).
- **Pagination & Infinite Scroll:** Navigate larger datasets via `Pagination.js` and `react-infinite-scroller`.
- **Date Filtering & Formatting:** Uses MUI X Date Pickers (`@mui/x-date-pickers`), `dayjs`, `moment`, and `millify`.
- **Global State Management:** Powered by Redux Toolkit and React-Redux.

## Tech Stack

- **Framework:** React (Create React App)
- **State Management:** Redux, Redux Toolkit, React-Redux
- **Charts:** Highcharts, `highcharts-react-official`
- **UI & Styling:** Material UI (`@mui/material`, `@mui/icons-material`, `@mui/x-date-pickers`), `styled-components`
- **Utilities:** `millify`, `dayjs`, `moment`, `react-infinite-scroller`, `react-icons`

## Getting Started

```bash
git clone https://github.com/brijeshyadav2312/GithubCommitAnalysis.git
cd GithubCommitAnalysis
npm install
npm start
```

### Build for Production

```bash
npm run build
```

## Project Structure

```text
src/
├── Redux/
│   ├── store.js
│   ├── action.js
│   └── Reducers/   # addDataReducer, pageNumber
└── components/     # Header, Profile, Card, ChartData, Pagination
```
