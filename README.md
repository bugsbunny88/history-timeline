# History Timeline

Browse 5,846 events from human history — from ancient Mesopotamia to the modern era — all in your browser.

No server, no accounts, no tracking. Just a fast, searchable interface built with Rust and WebAssembly.

**[Try it live](https://bugsbunny88.github.io/history-timeline/)**

## What's in here

- Filter by time period (Ancient through Contemporary), category (wars, politics, science, culture, events), and region
- Full-text search across titles and descriptions
- Sort by date, importance, or alphabetically
- Click any card for details and a Wikipedia link
- All 5,846 items load client-side — everything runs in your browser

## How it works

The historical data comes from a curated dataset spanning 3000 BCE to 2026 CE. A Python pipeline processes the raw data into a compact JSON file. A Rust app compiled to WebAssembly loads that JSON and handles all filtering, searching, and rendering locally.

The entire app is ~200KB of WASM + ~300KB of compressed data. No API calls after the initial page load.
