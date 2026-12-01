# Product image configuration

The catalogue lists active, non-demo products referenced by the configured campaign leaflet hotspots. Brand options are derived from matching campaign records in the current category and search results.

Upload a real product photograph to the site's images/products directory, then set the matching record in offer-data.js:

```json
{"image":"images/products/kipfilet.webp","imageFrame":{"fit":"contain","x":50,"y":50,"zoom":1,"offsetX":0,"offsetY":0}}
```

fit: contain or cover. x/y: 0–100 percent object alignment. zoom: 0.25–4. offsetX/Y: -100–100 percent translation. The same image and frame are used by cards and product details. With image null, the original flyer crop is shown. No public image editor or admin panel is installed. A later authenticated editor can write these fields.
