# Life OS

**A calm, hand-drawn home for your days.** Habits, plans, a journal, a library, goals, money and focus, all in one place. It works without an account, without a server and without the internet.

### [Open Life OS](https://gagan545.github.io/life-os/)

![The Today page, with a painted landscape, habits that grow as flowers and the book you are reading](screenshots/today.jpg)

## What is inside

| Room | What it does |
| --- | --- |
| **Today** | Your day on one page, next to a painted window that follows the time and the weather |
| **Habits** | Every habit is a flower that grows as you keep it |
| **Planner** | Tasks by day and week, repeating tasks and a list for someday |
| **Journal** | One page a day, a mood written as weather, and a memory album for photos |
| **Library** | A wooden bookshelf for your PDFs and paper books, with an open-book reader, highlights and quotes |
| **Goals** | A garden where goals grow by themselves, and a bucket list scrapbook |
| **Money** | Income, fixed expenses, daily spending and three kinds of savings |
| **Journey** | Your months and years in numbers and charts, and a Sunday newspaper about your week |
| **Focus** | A timer that is a train ride through changing scenery |

## A closer look

### Focus on a train

Start the timer and the whole screen becomes a journey. The train arrives when your time is up.

![A colourful steam train crossing green fields, with the time left above it](screenshots/focus-train.jpg)

### A bookshelf of your own

Add PDFs, then pull a book from the shelf and read it with pages that really turn.

![A wooden bookshelf with sixteen classic books, a small lamp house and a plant](screenshots/library.jpg)

### Money without the spreadsheet

Type `4.75 coffee` and press Enter. Rent, phone and pay days come back by themselves every month.

![The Money page at night, with coins flowing from income into expenses and savings](screenshots/money.jpg)

### A bucket list that comes to life

Write down a place. When you have been there, add your photos and the page is finished with a stamp.

![An open scrapbook with taped pictures, a few handwritten lines and a red DONE stamp](screenshots/bucket-list.jpg)

### Goals that grow

![Three goals growing as plants in a spring garden, with the bucket list book below](screenshots/goals.jpg)

<details>
<summary><strong>More pictures</strong></summary>

**Journal**

![A lined journal page in the autumn view](screenshots/journal.jpg)

**Journey**

![A month in numbers and habit charts in the winter view](screenshots/journey.jpg)

</details>

## Install it on a laptop

1. Open **[gagan545.github.io/life-os](https://gagan545.github.io/life-os/)** in Chrome or Edge.
2. Open **Settings**, the icon at the end of the menu.
3. Press **Install Life OS**. If you do not see the button, use the install icon in the address bar.
4. In Settings, press **Choose backup folder**, so the app saves a copy for you.

After that it opens from your Start menu and works offline. It is made for laptops.

## Your data stays yours

- Everything you write is saved only in your own browser, on your own computer.
- There is no account and no tracking, and your entries are never uploaded.
- If you turn on the weather, the app asks [Open-Meteo](https://open-meteo.com/) about the place you chose.
- Clearing your browser data also clears Life OS, so keep a backup.
- Backup files hold your private entries. Never put one in a public repository.

## How it is made

- One HTML file with plain JavaScript, CSS and canvas. No framework and no build step to run it.
- IndexedDB for storage, and a service worker so it opens offline.
- All scenes, plants, trains and books are drawn in code.
- Respects the system setting for reduced motion.

To run your own copy, download the repository and open `index.html`, or publish it with GitHub Pages.

## Thanks

- [PDF.js](https://mozilla.github.io/pdf.js/) by Mozilla, Apache License 2.0
- The fonts Shippori Mincho, Zen Maru Gothic and Klee One, SIL Open Font License

The names and numbers in the pictures are examples.
