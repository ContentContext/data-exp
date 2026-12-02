# data-exp

Data visualisation experiments.

## 1812-counted

A 3D scrollytelling rebuild of Charles Joseph Minard's 1869 map of Napoleon's Russian campaign.

- **3D map:** each leg of the march is a block. Its length is the distance, its width is the days and its height is the men lost, stacked by cause.
- **Left column:** one dot per man lost (424,000), newest on top, with a live 3D window.
- **2D map:** Minard's original redrawn flat, with band thickness for men, the northern corps and his retreat temperatures.
- **Right column:** each chapter's numbers, animated isometric terrain, Minard's temperatures and sourced facts.
- **Effects:** pixel-forming titles, generative ambient sound with a ticker, and a dark moment at −30°R.

Open `1812-counted/index.html` in a browser. It is a single file and loads three.js (r147) and Google Fonts from CDNs.

The split of losses by cause is a model, not a record. See "How this was made" at the end of the page for the method and sources.
