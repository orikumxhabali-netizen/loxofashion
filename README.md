# LOXO FASHION — Full Stack eCommerce Demo

Një marketplace modern për CodeFest, me katalog produktesh, kërkim, filtrim, shportë dhe checkout demonstrues.

## Veçoritë
- UI responsive me React, HTML dhe CSS.
- Katalog produktesh me kategori dhe renditje sipas çmimit/vlerësimit.
- Kërkim live sipas emrit, kategorisë dhe përshkrimit.
- Quick view për detajet e produktit.
- Favorites / wishlist.
- Shopping cart me ndryshim sasie dhe llogaritje automatike.
- Checkout demonstrues me validim të të dhënave.
- REST API me Express.
- Porositë ruhen në `server/data.json`.
- Konfirmim porosie me Order ID.

## Teknologjitë
React, JavaScript, HTML5, CSS3, Node.js, Express, REST API.

## Nisja
Kërkohet Node.js 18+.

```bash
npm install
npm run dev
```

Frontend: http://localhost:5173  
Backend health: http://localhost:4000/api/health

## Demo për jurinë
1. Shfaq katalogun dhe kategoritë.
2. Kërko një produkt dhe renditi sipas çmimit.
3. Hap Quick View.
4. Shto disa produkte në shportë dhe ndrysho sasinë.
5. Plotëso checkout-in demonstrues.
6. Trego Order ID dhe porositë e regjistruara në `server/data.json`.

## Shënime
Ky është prototip demonstrues: checkout nuk proceson pagesa reale dhe nuk dërgon porosi te shitësit. Për prodhim duhen autentikim, databazë e vërtetë, pagesa të integruara nga ofrues i licencuar, validim më i fortë, mbrojtje kundër abuzimit dhe politika privatësie.


LOXO-FASHION is a fashion-only storefront with clothing categories, a searchable brand filter, and a 100-label fashion brand directory. Product catalogue is clothing only.


## Product image update
Products 126-300 no longer use generic Unsplash placeholders. Their image URLs now point to genuine product photographs already used by products 1-125, selected by the closest available clothing category and gender. The original 125 image URLs and all product records, layout, and app functionality are preserved. Because the later 175 product names are generated catalogue entries, these are category-matched real product photos, not verified exact-SKU photos for every generated name.
