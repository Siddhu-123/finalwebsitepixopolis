# Pixopolis (final website)

> Front-end-only build of the Pixopolis NFT marketplace: a React UI for browsing drops, collections and creators, with account and cart pages.

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-yellow)

## At a glance
| | |
|---|---|
| **What** | Static React version of the Pixopolis marketplace interface |
| **Stack** | React 18, Create React App, plain CSS, local image assets |
| **Status** | Prototype (UI only, no API calls) |
| **Run it** | `cd pixopolis && npm start` |

## Features
- Three routes: home (`/`), account (`/Account`) and cart (`/Cart`).
- Home page switches panels from the left sidebar: dashboard, virtual land, create, collect, favourites and settings.
- Right sidebar switches between trending and top-creator views.
- Carousel with next/previous arrows built from local artwork in `src/images/`.
- Card grids for drops and groups of NFTs.
- Account page tabs: created, collections, NFTs, active listings, favourites.
- Nav bar pieces: wallet button, search bar, cart icon, account icon and theme toggle.
- Create screen with an image upload component.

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

1. `cd pixopolis`
2. `npm install`
3. `npm start` — opens `http://localhost:3000`
4. `npm run build` for a production build, `npm run deploy` publishes to GitHub Pages.

Note: `App.js` imports `react-router-dom`, but it is not listed in `package.json` dependencies, so `npm install` alone may leave that module missing. Add it before starting if the build fails.

## Project structure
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

## Tech stack
- React 18 with class and function components
- Create React App (`react-scripts` 5)
- React Router (imported in `App.js`)
- CSS files per page, SVG icons and JPG artwork stored locally
- `gh-pages` for deployment, homepage set to `https://siddhu-123.github.io/finalwebsitepixopolis` (the Pages site is not live at the moment)

## Notes
- This is the front-end-only variant of the Pixopolis marketplace; the data is hardcoded into components, so pages render without a server.
- The repository root only contains the `pixopolis/` folder.
