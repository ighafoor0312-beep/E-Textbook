# Algorithms & Data Structures — Interactive E-Textbook

> An interactive, self-guided web companion for studying **Heaps** and **Graphs**, built as a single static HTML file. Live tree visualizations, runnable case studies, and chapter quizzes — no installation, no build step, no server.

---

## 🚀 Live Demo

👉 **[Open the textbook](https://ighafoor0312-beep.github.io/e-textbook/)**

*Once you enable GitHub Pages (instructions below), the link above will be live.*

---

## 📖 What's inside

The textbook covers two data structures, each with the five blocks required by the project rubric:

| Block            | Heaps                                                | Graphs                                                            |
| ---------------- | ---------------------------------------------------- | ----------------------------------------------------------------- |
| **Theory**       | Max-Heap & Min-Heap definitions, complexity, uses    | BFS, DFS, Dijkstra; adjacency list vs matrix                      |
| **Methodology**  | Recommended path, time estimate, prerequisites       | Same — tailored to graph traversal study                          |
| **Interactive**  | Live Max/Min-Heap visualizer (insert / delete / extract / random / build) | BFS / DFS / Dijkstra step-through on a 5-vertex case-study graph |
| **Practice**     | Top-K trending items — full Python (production + educational from-scratch class) | Shortest travel time — full `Graph` class + Dijkstra with path reconstruction |
| **Assessment**   | 7 questions: 5 MCQ + 1 matching + 1 case study       | 7 questions: 5 MCQ + 1 matching + 1 case study                    |

Plus a dedicated **User Guide** chapter (tech stack, navigation, system requirements, references).

---

## ✨ Features

- 🎨 **Polished editorial design** — cream + terracotta palette, Lora serif headings, Inter body, JetBrains Mono code blocks
- 🌳 **Live tree visualizer** — watch sift-up and sift-down animations one frame at a time
- 🔁 **Max-Heap ↔ Min-Heap toggle** — switching modes silently re-heapifies the array under the new property
- 🎲 **Random fill / build-from-list / delete-by-value** — exercise every heap operation interactively
- 🗺️ **Graph algorithm comparison** — run BFS, DFS, and Dijkstra from any source on the same instructional graph and watch the tentative-distance labels evolve
- 📝 **Mixed-format assessment** — MCQ, matching dropdowns, and case-study questions; final score persisted to localStorage
- 📱 **Mobile-responsive** — readable down to ~380 px viewport
- 🚫 **Zero dependencies** — single HTML file, opens offline in any modern browser

---

## 🛠️ Tech stack

| Layer             | Technology                                                |
| ----------------- | --------------------------------------------------------- |
| Markup & layout   | HTML5, CSS3 (Custom Properties, Grid, Flexbox)            |
| Typography        | Lora (display), Inter (body), JetBrains Mono (code) — via Google Fonts |
| Visualizations    | Vanilla JavaScript + HTML5 Canvas 2D API                  |
| Persistence       | `localStorage` (quiz history)                             |
| Icons             | Inline SVG symbol library (Lucide-style strokes)          |
| Build / runtime   | **None.** Pure static — no bundler, transpiler, or server |

The entire textbook is **one self-contained `.html` file**.

---

## 📂 Repository layout

```
.
├── index.html              # The entire e-textbook (open this in a browser)
├── README.md               # You're reading it
└── screenshots/            # (Optional) preview images for this README
    ├── cover.png
    ├── heap-visualizer.png
    └── quiz.png
```

---

## ▶️ Running locally

The textbook is a static file — there is nothing to install.

```bash
# Option 1: just open it
open index.html                 # macOS
xdg-open index.html             # Linux
start index.html                # Windows

# Option 2: serve over localhost (some browsers prefer this for fonts)
python3 -m http.server 8000
# then visit http://localhost:8000
```

**System requirements**

| Component  | Minimum                                  | Recommended                  |
| ---------- | ---------------------------------------- | ---------------------------- |
| Browser    | Chrome 90 / Firefox 88 / Edge 90 / Safari 14 | Latest Chromium-based browser |
| Display    | 1024 × 600 px                            | 1440 × 900 px or higher      |
| JavaScript | Must be enabled                          | —                            |

---

## 🌐 Hosting on GitHub Pages

The textbook is a single static HTML file — perfect for free hosting on GitHub Pages.

**One-time setup:**

1. Push this repository to GitHub (public).
2. Go to **Settings → Pages**.
3. Under **Source**, select **Deploy from a branch**.
4. Pick branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. Wait ~30 seconds; GitHub will publish the site at:

   ```
   https://ighafoor0312-beep.github.io/e-textbook/
   ```


## 🧭 How to study with this textbook

The intended path through each chapter is:

1. **Skim Theory** — get the definitions and complexity bounds in your head.
2. **Open Interactive** — run a few inserts and extractions; *see* the property restored each time.
3. **Re-read Theory** — now the algebra clicks because you've watched it.
4. **Trace Practice on paper** — hand-simulate the case study before reading the Python.
5. **Take Assessment cold** — no peeking. Aim for ≥ 80 %.

Allow ~2.5 hours per chapter for first-pass mastery.

---

## 📚 References

The content is grounded in the standard algorithms canon:

- Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022). *Introduction to Algorithms*, 4th ed. MIT Press.
- Sedgewick, R., & Wayne, K. (2011). *Algorithms*, 4th ed. Addison-Wesley.
- Skiena, S. S. (2020). *The Algorithm Design Manual*, 3rd ed. Springer.
- Kleinberg, J., & Tardos, É. (2005). *Algorithm Design*. Pearson.
- Williams, J. W. J. (1964). "Algorithm 232: Heapsort." *CACM* 7(6), 347–348.
- Floyd, R. W. (1964). "Algorithm 245: Treesort 3." *CACM* 7(12), 701.
- Dijkstra, E. W. (1959). "A note on two problems in connexion with graphs." *Numerische Mathematik* 1, 269–271.
- Tarjan, R. E. (1972). "Depth-first search and linear graph algorithms." *SIAM J. Comput.* 1(2), 146–160.

---

## 📄 License

Released for educational use as a course project. Algorithm content adapted from the references above; the implementations and visualizations are original work.

---

## 👤 Author

**[Ghafoor Ibrahimi]** — CS 301, Algorithms and Data Structures, Week 15 Project.
