<a id="readme-top"></a>

<div align="center">

<!-- No screenshot in the repo; the component-flow diagram below is the main visual. -->
<h1>Pixopolis (final website)</h1>

<p><b>A front-end-only build of the Pixopolis NFT marketplace: a React UI for browsing drops, collections and creators, with account and cart pages.</b><br/>
All data is hardcoded in the components, so the pages render without a server.</p>

<p>
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white" alt="CSS" />
  <img src="https://img.shields.io/badge/status-prototype-yellow" alt="Status: prototype" />
</p>

</div>

## Highlights

- **Static UI prototype.** React 18 with Create React App and plain CSS; no API calls or web3 code in this repo.
- **Three routed pages.** `App.js` maps `/`, `/Account` and `/Cart`, with a shared navigation bar outside the routes.
- **State-driven panels.** A single numeric `dash` state in `homepage.jsx` selects the dashboard, virtual land, create, collect, favourites or settings panel.
- **Local artwork only.** Carousel and card grids are built from images stored in `src/images/`, so the UI runs offline.
- **Tabbed account view.** `accountpage.jsx` switches between created, collections, NFTs, favourites and active listings.

## Features

### Browsing

- **Three routes.** Home (`/`), account (`/Account`) and cart (`/Cart`).
- **Left sidebar panels.** Home switches panels for dashboard, virtual land, create, collect, favourites and settings.
- **Right sidebar views.** Switches between trending and top-creator views.
- **Carousel.** Next/previous arrows built from local artwork in `src/images/`.
- **Card grids.** Drops and groups of NFTs.

### Account and navigation

- **Account tabs.** Created, collections, NFTs, active listings and favourites.
- **Nav bar pieces.** Wallet button, search bar, cart icon, account icon and theme toggle.
- **Create screen.** Includes an image upload component.

## How it works

```mermaid
flowchart LR
  A["BrowserRouter"] --> B["Nav bar"]
  A --> C["Homepage"]
  A --> D["Account page"]
  A --> E["Cart page"]
  C --> F["Sidebar panel state"]
  C --> G["Carousel index state"]
  D --> H["Account tab state"]
```

`App.js` renders the shared nav bar and picks one of three pages from the URL. The homepage holds a `dash` number that the sidebars update to swap the main panel, while the carousel keeps its own translate and index values for next/previous controls. The account page holds a tab string and renders the matching tab component. Nothing fetches remote data: every list and image comes from local component data and `src/images/`.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| Home dashboard and carousel | ✅ Done | `src/components/main/` |
| Sidebar navigation between panels | ✅ Done | state switch in `homepage.jsx` |
| Account page tabs | ✅ Done | `src/components/accountpage/` |
| Cart page | 🚧 In progress | placeholder that renders `hi` |
| Backend / wallet integration | ⏳ Planned | no API calls or web3 code in this repo |

## Quick start

Prerequisites: Node.js and npm.

1. Enter the app folder:

   ```bash
   cd pixopolis
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm start         # opens http://localhost:3000
   ```

4. Build or publish:

   ```bash
   npm run build     # production build
   npm run deploy    # publishes to GitHub Pages
   ```

Note: `App.js` imports `react-router-dom`, but it is not listed in `package.json` dependencies, so `npm install` alone may leave that module missing. Add it before starting if the build fails.

<details>
<summary><b>Project structure</b></summary>

```
finalwebsitepixopolis/
└── pixopolis/
    ├── public/               # CRA index.html, favicon, manifest
    └── src/
        ├── App.js            # routes: home, account, cart
        ├── App.css           # all page styling
        ├── components/
        │   ├── nav/          # top bar, wallet, search, cart icon
        │   ├── leftsidebar/  # categories, filters, marketplace menu
        │   ├── main/         # carousel, cards, create screen, footer
        │   ├── rightsidebars/# creators, collectors, follow, trending
        │   └── accountpage/  # tabbed account views
        └── images/           # artwork and icons used by the UI
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| UI | React 18 with class and function components |
| Build | Create React App (`react-scripts` 5) |
| Routing | React Router (imported in `App.js`) |
| Styling | CSS files per page, SVG icons and JPG artwork stored locally |
| Deployment | `gh-pages`, homepage set to `https://siddhu-123.github.io/finalwebsitepixopolis` (the Pages site is not live at the moment) |

## Known limitations

- This is the front-end-only variant of the Pixopolis marketplace; the data is hardcoded into components, so pages render without a server.
- The repository root only contains the `pixopolis/` folder.

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
