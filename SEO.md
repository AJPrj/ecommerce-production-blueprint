# Product discovery and share previews

Published product URLs use stable slugs. An admin name edit does not change an
existing slug; UUID product URLs continue to resolve through the public catalog API.
The sitemap includes only active, published products.

Set `STOREFRONT_PUBLIC_ORIGIN` on the backend to the canonical HTTPS origin (for
example, `https://eyeonbay.com`). Loopback HTTP is allowed for local development.
The default is `https://eyeonbay.com`. Sitemap and initial product HTML use this
configured origin, independent of incoming Host/forwarded headers. The deployment
must set it to the actual public domain if the default is not correct.

The frontend Nginx routes `/product/{slug}` to the backend HTML endpoint. That
response includes a product title, description, canonical URL, Open Graph, Twitter
Card and Product JSON-LD before JavaScript runs. `/product-bootstrap.js` then loads
the current Vite entry and styles from the same-origin `/index.html`, so frontend
asset hashes remain independent of the backend build. The React detail page still
updates metadata during in-app navigation. A direct product URL in maintenance or
staff preview returns a `503` HTML document with `noindex` and boots the same app,
which displays the existing maintenance or preview experience.

Deploy the backend with the HTML endpoint and public-origin setting before the
matching frontend Nginx configuration. Test a direct product URL using an HTTP
client or a crawler with JavaScript disabled; the initial response must contain the
product tags. After `npm run build`, `npm run check:product-bootstrap` verifies that
the loader finds the current built entry and stylesheet. The Nginx route is
required in production; Vite's development server
continues to serve client-rendered product pages.
