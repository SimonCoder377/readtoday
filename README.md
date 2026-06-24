# ReadToday

A minimalist, single-file reading progress tracker that runs entirely in your browser. Plan your daily reading, watch your progress on a calendar, and predict when you'll finish.

No backend, no build step, no dependencies — just open `index.html`.

## Features

- **Multi-book tracking** — manage any number of books in parallel, each with its own progress and records
- **Adaptive calendar** — every day shows the page you should reach, recomputed from your *current* progress (not a fixed plan)
- **Smart predictions** — automatically estimates the completion date based on your daily goal
- **Deadline awareness** — set an optional deadline; the app shows days remaining and the pace required to make it
- **Daily targets** — clear "you're on page X, read N more to reach page Y" hints
- **Reading history** — automatic per-day log of your progress
- **Local-first** — all data is stored in your browser's `localStorage`; nothing leaves your device
- **Zero dependencies** — pure HTML, CSS, and vanilla JavaScript in a single file

## Quick Start

```bash
git clone https://github.com/<your-username>/readtoday.git
cd readtoday
# Open index.html in your browser — that's it.
```

Or just download `index.html` and double-click it.

## Usage

1. Click the **+** button to add a book (title, total pages, daily goal, start page, start date, optional deadline).
2. Each day, enter the page you've reached and hit **Submit**.
3. The dashboard, calendar, and projected completion date update automatically.
4. Use **&#9998;** to edit a book, **&times;** to delete it, and the dropdown to switch between books.

## Data Model

All data is stored under the `readtoday_books` key in `localStorage`:

```json
{
  "activeId": "b1",
  "books": [
    {
      "id": "b1",
      "title": "Field and Wave Electromagnetics",
      "author": "David K. Cheng",
      "totalPages": 668,
      "startPage": 109,
      "currentPage": 130,
      "dailyGoal": 10,
      "startDate": "2026-05-26",
      "deadline": "2026-09-15",
      "records": [
        { "date": "2026-05-26", "page": 119 },
        { "date": "2026-05-27", "page": 130 }
      ]
    }
  ]
}
```

To back up your data, run this in the browser console:

```js
copy(localStorage.getItem('readtoday_books'))
```

## Tech Stack

| Layer | Choice | Why |
| ----- | ------ | --- |
| Markup | HTML5 | Native, no compiler |
| Styling | CSS3 (Grid, Flexbox, transitions) | Sufficient without a framework |
| Logic | Vanilla JavaScript (ES6+) | Zero build, runs anywhere |
| Storage | `localStorage` | No backend needed for personal use |

Total: one HTML file, ~600 lines.

## Project Structure

```
readtoday/
├── index.html      # The entire app
├── README.md       # This file
├── CHANGELOG.md    # Release notes
├── LICENSE         # MIT
└── .gitignore
```

## Roadmap

- [ ] Export/import data as JSON
- [ ] Per-book reading-time estimates
- [ ] Streak tracking and stats
- [ ] PWA support for offline use on mobile
- [ ] Optional sync via a self-hosted backend

## Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you'd like to change.

## License

[MIT](./LICENSE) © 2026 ReadToday contributors
