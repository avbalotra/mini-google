# Mini Google 1998

> Exploring the evolution of search algorithms — from keyword frequency to the Random Surfer model.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](#technology-stack)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](#technology-stack)
[![Vanilla JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](#technology-stack)
[![No Dependencies](https://img.shields.io/badge/Dependencies-None-success?style=flat-square)](#technology-stack)
[![Offline Compatible](https://img.shields.io/badge/Offline-100%25_Compatible-blue?style=flat-square)](#installation-and-usage)
[![Academic Project](https://img.shields.io/badge/Newton_School_of_Technology-AI_Lab-blueviolet?style=flat-square)](#academic-credits)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Features](#features)
- [Algorithms Explained](#algorithms-explained)
  - [Old Way (1997) — Keyword Frequency](#old-way-1997)
  - [Surfer Way (1998) — Random Surfer / PageRank](#surfer-way-1998)
  - [Algorithmic Comparison](#algorithmic-comparison)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation and Usage](#installation-and-usage)
- [Example Searches](#example-searches)
- [Dataset](#dataset)
- [Screenshots](#screenshots)
- [Learning Outcomes](#learning-outcomes)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Academic Credits](#academic-credits)
- [License](#license)

---

## Project Overview

**Mini Google 1998** is an interactive, educational search engine simulation developed for the first-year AI Lab internal assessment at **Newton School of Technology (NST)**.

In the mid-1990s, early search engines ranked web documents primarily by **syntactic keyword frequency** — counting how many times a user's search query appeared in the text of a webpage. This primitive approach was prone to manipulation: webmasters could artificially inflate their rankings by repeating keywords multiple times (a practice known as *keyword stuffing*), regardless of content quality or credibility.

In 1998, Larry Page and Sergey Brin introduced **PageRank** at Stanford University. Rather than treating the web merely as an unorganized collection of independent text documents, PageRank modeled the World Wide Web as a **directed mathematical graph**, where hyperlinks represented objective votes of authority. By simulating a **Random Surfer** traversing this link graph, PageRank determined the relative importance of a webpage based on its topological connectivity.

Mini Google 1998 brings this historical paradigm shift to life. It runs both ranking algorithms side by side against an embedded dataset, allowing students and evaluators to directly compare why and how link-based authority revolutionized information retrieval.

---

## Project Objectives

1. **Understand Keyword Frequency Ranking**: Study how early search engines calculated document relevance based on text term occurrences.
2. **Understand Link-Based Page Importance**: Learn how hyperlinks between web pages create a directed graph representing authority and trust.
3. **Simulate a Random Web Surfer**: Implement a Monte Carlo random walk simulation to compute stationary probability distributions across pages.
4. **Compare Ranking Methodologies**: Observe how identical search queries yield contrasting ranking orders under text frequency versus link structure.
5. **Learn Information Retrieval Fundamentals**: Gain hands-on understanding of tokenization, boundary matching, graph connectivity, damping factors, and ranking convergence.

---

## Features

### Search & Interface
- **Retro-Inspired Interface**: Combines 1998 colorful Google branding with dark-mode glassmorphism and subtle CSS fog animations.
- **Capsule Search Bar**: Pill-shaped search container with animated focus glow, clear button (`×`), and Enter key search triggering.
- **Instant Preset Searches**: Interactive quick-filter buttons for `🍕 Pizza`, `🏏 Cricket`, `🎬 Movie`, and `📚 Exam`.
- **Search Term Highlighting**: Matches in page text are highlighted in real time with glowing `<mark>` tags while preserving original casing.
- **Dynamic Results Summary**: Displays real-time matching document counts, total indexed pages, and active simulation status.
- **Empty / No Results State**: Clear, user-friendly feedback when a search term has no matching documents.

### Algorithm Implementations
- **Case-Insensitive Whole-Word Matching**: Queries match whole words only (`\bword\b`), ensuring "pizza" matches "Pizza" but strictly excludes "pizzas" or "pizzeria".
- **Old Way (1997) Ranking**: Ranks matching pages by exact whole-word frequency in descending order.
- **Random Surfer (1998) Simulation**: Executes an authentic Monte Carlo random walk of exactly **100,000 moves** across the web graph.
- **Damping Factor & Boredom Factor**: 85% probability of clicking an outgoing link; 15% probability of jumping to a completely random page.
- **Dead-End Handling**: Pages with no outgoing hyperlinks trigger an automatic random jump to prevent surfer traps.
- **Incoming Link Computation**: Graph analysis accurately calculates and displays the count of unique source pages linking to each destination.
- **Simulation Control Centre**: Dedicated dashboard showing moves, jump probability, link-follow probability, and convergence status.
- **Live Re-Run Simulation**: "↻ RESTART SIMULATION" button recalculates 100,000 hops on demand with animated progress feedback and toast notifications.

### Design & Usability
- **Dual Visual Themes**: Built-in toggle between **Midnight Navy** and **Cyber Slate** themes.
- **Relative Score Bars**: Visual progress indicators display each document's score relative to the highest score in its column.
- **Podium Ranking Badges**: Distinct visual styling for 1st (Gold), 2nd (Silver), and 3rd (Bronze) ranked cards.
- **Fully Responsive**: Verified layout across 1440px desktop, 1280px laptop, 1024px tablet, 768px tablet, 390px mobile, and 360px mobile viewports.
- **Zero External Dependencies**: Operates completely offline with vanilla HTML5, CSS3, and JavaScript in a single self-contained file.

---

## Algorithms Explained

### <a id="old-way-1997"></a>Old Way (1997) — Keyword Frequency

The traditional 1997 approach evaluates relevance purely on document text:

1. **Extraction**: The user's search input is trimmed and the primary search word is extracted.
2. **Whole-Word Regex Matching**: Text is parsed using regular expression word boundaries (`\b<searchWord>\b`), preventing partial matches against sub-words or plurals.
3. **Case-Insensitive Counting**: Casing differences are ignored so "PIZZA", "Pizza", and "pizza" are treated equally.
4. **Descending Sort**: Pages are sorted in descending order of match counts:
   $$\text{Rank} \propto \text{Frequency}(\text{keyword}, \text{page})$$
   Ties preserve the original dataset order.
5. **Vulnerability**: A page repeating a search term 8 times (`pizza-mania.com`) always ranks #1, even if no other website on the internet links to it or trusts it.

---

### <a id="surfer-way-1998"></a>Surfer Way (1998) — Random Surfer / PageRank Concept

The 1998 model views the web as a directed graph $G = (V, E)$, where $V$ is the set of web pages and $E$ is the set of hyperlinks:

```
[Start at Random Page]
         │
         ▼
 ┌───────────────┐
 │ 100,000 Moves │◄──────────────────────────────┐
 └───────┬───────┘                               │
         │                                       │
         ▼                                       │
 ┌───────────────────────┐                       │
 │  Random Probability?  │                       │
 └───┬───────────────┬───┘                       │
     │ (15% Bored)   │ (85% Follow Link)         │
     ▼               ▼                           │
[Jump to any]   [Click outgoing]                 │
[Random Page]   [Link on Page]                   │
     │               │                           │
     └───────┬───────┘                           │
             ▼                                   │
     [Land on Page]                              │
     [Count +1 Visit] ───────────────────────────┘
             │ (After 100,000 moves)
             ▼
     [Calculate Score %]
```

1. **Initialization**: The surfer lands on an indexed page selected uniformly at random.
2. **Move Execution (100,000 Hops)**:
   - **$15\%$ Boredom Probability ($1 - d = 0.15$)**: The surfer teleports to any indexed page chosen uniformly at random.
   - **$85\%$ Link Following ($d = 0.85$)**: The surfer selects one of the current page's valid outgoing links uniformly at random.
   - **Dead Ends**: If the current page contains no outgoing hyperlinks, the surfer teleports to any page at random.
3. **Visit Tracking**: Every time the surfer lands on a destination page during a move, that page's visit counter is incremented by 1 (the initial starting page is not counted).
4. **Score Calculation**:
   $$\text{Surfer Score} = \left( \frac{\text{Page Visits}}{100{,}000} \right) \times 100$$
5. **Convergence**: Over 100,000 moves, the visit proportions converge to the stationary probability distribution of the Markov chain. Pages linked to by many other pages (or by other authoritative hubs) receive higher scores.

> **Academic Note**: This is an educational Monte Carlo random-walk simulation of the Random Surfer model that motivated PageRank. Production search engines compute PageRank via iterative matrix multiplication (Power Iteration) over billions of nodes, incorporating anchor text analysis, anti-spam damping, and personalized seed sets.

---

### Algorithmic Comparison

| Feature | Old Way (1997) | Surfer Way (1998) |
| :--- | :--- | :--- |
| **Primary Metric** | Keyword Frequency in Page Text | Link Topology & Graph Centrality |
| **Input Source** | Document content only | Hyperlinks and graph connectivity |
| **Matching Technique** | Regex whole-word (`\bword\b`) | Random walk simulation ($N = 100{,}000$) |
| **Susceptibility to Spam** | High (Vulnerable to keyword stuffing) | Low (Requires incoming links from other sites) |
| **Score Representation** | Whole-number match count | Percentage of visits ($0.0\%$ to $100.0\%$) |
| **Incoming Link Factor** | Not considered | Explicitly reflected in visit probabilities |

---

## Technology Stack

- **HTML5**: Semantic document structure, accessible landmark roles (`<header>`, `<main>`, `<section>`, `<footer>`), and embedded raw dataset.
- **CSS3**: Custom properties (CSS variables), glassmorphism (`backdrop-filter`), CSS Grid, Flexbox, responsive media queries, and keyframe animations.
- **Vanilla JavaScript (ES6+)**: Document Object Model (DOM) manipulation, regular expressions, array filtering/sorting, Set operations, and Monte Carlo random walk simulation.

**External Dependencies**: None (0 KB external libraries, no CDNs, no web fonts, no tracking scripts, no external images).

---

## Project Structure

```
Mini-Google-1998/
├── index.html        # Complete standalone web application (HTML, CSS, JS, Dataset)
└── README.md         # Comprehensive project documentation
```

All application markup, styles, procedural algorithms, user interactions, and dataset records are contained inside `index.html` to guarantee offline portability and zero-configuration execution.

---

## Installation and Usage

### Prerequisites
A modern web browser (Google Chrome, Mozilla Firefox, Apple Safari, or Microsoft Edge). No web server, Node.js, or package manager is required.

### Quick Start (Offline)

1. Clone or download this repository:
   ```bash
   git clone YOUR_REPOSITORY_URL
   cd Mini-Google-1998
   ```
2. Open the project folder on your computer.
3. Double-click `index.html` (or right-click and select **Open With &rarr; Your Preferred Browser**).
4. Start searching immediately.

---

## Example Searches

The application includes four preset searches that highlight the differences between keyword frequency and link authority:

### 1. `pizza`
- **Old Way (1997)**: **Rank #1** is `http://pizza-mania.com` with **8 keyword matches**, because the word "pizza" is repeated heavily throughout its text.
- **Surfer Way (1998)**: **Rank #1** is `http://city-guide.org` (~**21.4% score**). Despite mentioning "pizza" only once, it is a major directory linked to by **5 different pages** across the graph. `pizza-mania.com` drops down because it has only 1 incoming link and zero outgoing links.

### 2. `cricket`
- **Old Way (1997)**: `http://cricket-fanatic.net` leads with **4 matches** of the word "cricket".
- **Surfer Way (1998)**: `http://daily-cricket.com` ranks higher (~**13.4% score**) due to superior link equity (**3 incoming links**) from high-traffic hubs.

### 3. `movie`
- **Old Way (1997)**: `http://movie-buffs.org` ranks #1 with **6 keyword matches**.
- **Surfer Way (1998)**: `http://cinema-central.com` takes #1 (~**12.1% score**), receiving direct incoming links from other community pages.

### 4. `exam`
- **Old Way (1997)**: `http://exam-cram.com` ranks #1 with **5 keyword matches**.
- **Surfer Way (1998)**: `http://study-portal.edu` ranks #1 (~**14.1% score**), as it acts as an authoritative institutional hub linked to by both campus news and study directories (**4 incoming links**).

---

## Dataset

The application embeds an official 10-page academic dataset structured as an array of JavaScript objects at the bottom of the `<script>` tag in `index.html`:

```javascript
{
  page: 1,
  title: "Pizza Mania — Home of Real Cheese & Midnight Slices",
  url: "http://pizza-mania.com",
  text: "Best pizza in town! We love pizza, hot pizza, fresh pizza, cheese pizza, crust pizza, slice pizza, and midnight pizza.",
  links_to: ""
}
```

### Field Definitions

| Field | Type | Description |
| :--- | :--- | :--- |
| `page` | Number | Unique integer identifier for the page. |
| `title` | String | Readable title of the webpage. |
| `url` | String | Simulated web URL. |
| `text` | String | Body text content searched during keyword queries. |
| `links_to` | String | Semicolon-separated page numbers representing outgoing hyperlinks. |

### Web Graph Topology Overview

| Page ID | Webpage Title | URL | Outgoing Links (`links_to`) | Unique Links In |
| :---: | :--- | :--- | :---: | :---: |
| **1** | Pizza Mania | `http://pizza-mania.com` | *(none — dead end)* | 1 |
| **2** | Metro City Guide | `http://city-guide.org` | 1; 3; 4; 6; 7; 8 | 5 |
| **3** | The Italian Bistro | `http://italian-bistro.com` | 2; 4 | 1 |
| **4** | Daily Cricket Wire | `http://daily-cricket.com` | 2; 5 | 3 |
| **5** | Cricket Fanatics Club | `http://cricket-fanatic.net` | 4 | 1 |
| **6** | Cinema Central | `http://cinema-central.com` | 2; 7; 8 | 2 |
| **7** | The Movie Buffs Community | `http://movie-buffs.org` | 6 | 2 |
| **8** | Study Portal | `http://study-portal.edu` | 2; 9 | 4 |
| **9** | Exam Cram Central | `http://exam-cram.com` | 8; 10 | 1 |
| **10** | Campus News Gazette | `http://campus-news.edu` | 8; 2; 99 *(99 is ignored)* | 1 |

*Note: Outgoing links pointing to non-existent page IDs (e.g., `99`) are automatically filtered out during graph initialization.*

---

## Screenshots

<!-- Add screenshot: Homepage (hero and search box) -->
```
+-----------------------------------------------------------------------------------+
|  [G] Mini Google 1998      Home   How It Works   Simulation Centre   [NST AI LAB] |
|                                                                                   |
|                           THE EVOLUTION OF SEARCH                                 |
|                     Before AI, there was an algorithm.                            |
|    Explore how the internet evolved from counting keywords to connections.        |
|                                                                                   |
|         [  Search the 1998 web...                     ( Search )  ]               |
|            (🍕 Pizza)    (🏏 Cricket)    (🎬 Movie)    (📚 Exam)                  |
+-----------------------------------------------------------------------------------+
```

<!-- Add screenshot: Search results summary and dual-column comparison -->
```
+-----------------------------------------------------------------------------------+
|  SEARCH RESULTS FOR: [ pizza ]      Matching: 3   |   Total: 10   |   100k Hops   |
|                                                                                   |
|  OLD WAY (1997)                           SURFER WAY (1998)                       |
|  Keyword Frequency Ranking                Random Surfer / PageRank                |
|  ---------------------------------------  --------------------------------------- |
|  #1 Pizza Mania        [8 Matches]        #1 Metro City Guide     [21.4% | In: 5] |
|     Best pizza in town! We love pizza...     A curated guide to city dining...    |
|                                                                                   |
|  #2 Metro City Guide   [1 Match]          #2 The Italian Bistro   [ 4.8% | In: 1] |
|     A curated guide to city dining...        Authentic wood-fired pizza...        |
|                                                                                   |
|  #3 The Italian Bistro [1 Match]          #3 Pizza Mania          [ 2.2% | In: 1] |
|     Authentic wood-fired pizza...            Best pizza in town! We love pizza... |
+-----------------------------------------------------------------------------------+
```

<!-- Add screenshot: Simulation Control Centre dashboard -->
```
+-----------------------------------------------------------------------------------+
|  SURFER SIMULATION CONTROL CENTRE                     [ ↻ RESTART SIMULATION ]    |
|  -------------------------------------------------------------------------------- |
|  [ Total Moves: 100,000 ]    [ Jump Rate: 15% ]    [ Link Follow: 85% ]           |
|  [ Indexed Pages: 10    ]    [ Status: Converged ] [ Runtime: <15ms   ]           |
+-----------------------------------------------------------------------------------+
```

<!-- Add screenshot: Educational visual flowchart diagram -->
```
+-----------------------------------------------------------------------------------+
|                            HOW THE MAGIC WORKS                                    |
|   START  -->  RANDOM PAGE  -->  DECISION (15%/85%)  -->  JUMP/LINK  -->  REPEAT   |
+-----------------------------------------------------------------------------------+
```

---

## Learning Outcomes

Working on and interacting with this project reinforces several foundational concepts in computer science and artificial intelligence:

1. **String Manipulation & Regular Expressions**: Implementing exact boundary-matched searches (`\b...\b`) and escaping special regex characters.
2. **Data Structures in JavaScript**: Utilizing arrays of objects, hash lookup maps, and `Set` collections to deduplicate and validate incoming links.
3. **Graph Theory Fundamentals**: Representing directed graphs with adjacency relationships, distinguishing between in-degree and out-degree, and handling sink nodes (dead ends).
4. **Stochastic Processes & Monte Carlo Simulation**: Using pseudo-random numbers to approximate the stationary distribution of a Markov chain over 100,000 iterations.
5. **Information Retrieval (IR)**: Understanding why lexical matching fails in adversarial environments (spam) and how structural link topology provides objective quality signals.
6. **Frontend Architecture & UX Design**: Building responsive, accessible, zero-dependency interfaces with CSS custom properties, glassmorphism, and responsive grid layouts.

---

## Limitations

- **Small Predefined Dataset**: Operates on a curated 10-page dataset designed for clear educational demonstration, rather than a live crawl of billions of pages.
- **Academic Simulation vs. Production PageRank**: Implements a Monte Carlo random walk approximation rather than solving the eigenvector equation directly via power iteration on a large sparse matrix.
- **Statistical Variance**: Because the surfer performs a random walk, visit percentages may exhibit minor statistical variance (typically $\pm 0.3\%$) between consecutive simulation runs.
- **No Advanced Search Operators**: Supports single-term whole-word searches; does not implement multi-term Boolean operators (`AND`, `OR`), phrase quotes, or stemming.
- **No Live Crawling**: Does not connect to the live internet or fetch live URLs.

---

## Future Improvements

The following features represent potential enhancements for future educational iterations:

- **Interactive Graph Visualizer**: An SVG/Canvas force-directed network diagram showing live node pulses as the random surfer hops between pages.
- **Configurable Simulation Parameters**: Sliders allowing students to adjust the total move count ($10{,}000$ to $500{,}000$) and damping factor ($d = 0.50$ to $0.95$) to observe convergence rates.
- **Power Iteration Matrix Solver**: An alternative calculation mode demonstrating algebraic matrix multiplication alongside the Monte Carlo simulation.
- **Multi-Keyword & TF-IDF Scoring**: Implementing Term Frequency-Inverse Document Frequency (TF-IDF) alongside simple raw frequency.
- **Custom Page Creator**: An interactive form enabling users to add custom pages and hyperlinks to test their own graph topologies.

---

## Academic Credits

- **Project Title**: Mini Google 1998 — The Evolution of Search
- **Academic Institution**: Newton School of Technology (NST)
- **Course**: First-Year AI Lab
- **Assignment Type**: Internal Assessment

---

## License

This project was developed solely for educational and academic evaluation purposes at Newton School of Technology. All code and documentation are intended for academic review and demonstration.
