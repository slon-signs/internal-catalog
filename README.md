# SLON Signs – Internal Catalog

Owner: SLON Signs (Enseignes SLON Signs), GitHub organization slon-signs.
Live site: https://slon-signs.github.io/internal-catalog/

## Data

The catalog reads ONE file: https://slon-signs.github.io/catalog/data/products.csv
(repo slon-signs/catalog: gh-pages/data/products.csv, copy in master/public/data/products.csv).
Photos: https://slon-signs.github.io/catalog/products-img/CODE.png

Public columns only: Product Code, Name, Category, Description, Picture, Installation, Type, Status.
Never upload costs, materials, machines, notes, quote specs, costing links or Drive links – GitHub keeps history, so anything uploaded stays public.

Known issue: the 'New Catalog' view (src/Pages/CatalogV2) expects tabs that no longer exist; the Legacy view works.

## Updates

Only Constantin decides catalog updates. Claude or GPT does the work and logs every update in the SLON and Constantin Journal Log.

## Building the app

React (Create React App). npm install, npm start (local), npm run build. The build output is served from the gh-pages branch.
