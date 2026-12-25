# port3

Portfolio site for Rahul Singh Ghanghas, systems and BI analyst. A dark, futuristic design: the hero draws the real nightly data pipeline live on a canvas (Infor Momentum, ProjectDox, ePermits, Govolution and SAP into SQL Server, out to Power BI, SSRS and Excel), the case studies slide sideways as the page scrolls, and the figures count up when they come into view.

A single static page: `index.html`, `styles.css`, `script.js` and `favicon.svg`. No build step and no dependencies beyond Google Fonts (Unbounded, Inter, JetBrains Mono).

## Browser support

The sideways case-study scroll uses CSS scroll-driven animations. Browsers without them, phones and anyone with reduced motion turned on get a swipeable row of cards instead. Reduced motion also stops the pipeline animation and the count-up.

## Preview locally

```
python -m http.server 8000
```

## Publish

Any static host works, including Cloudflare Pages or GitHub Pages from the `main` branch, root folder.
