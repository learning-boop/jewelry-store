# Anjaneya Jewellery

Home page and online shop for Anjaneya Jewellery: bridal sets, temple and antique gold, diamonds, bangles and earrings.

Plain HTML, CSS and JavaScript in `index.html`. Product photos are in `assets/`. The oval photos in the product quick view are in `assets/oval/` (same name as the shop photo). The bride in the scrolling bridal look is in `assets/bride/`: one photo without jewellery, plus one cut-out per piece laid over it (AI-made from the shop's product photos). The temple scene and round photos for "A name for gold since 1985" are in `assets/story/`. The pictures for the scrolling gold film are in `assets/film/`. There is no build step: serve the folder with any static server, for example:

```
python -m http.server 8766
```

Product prices are placeholders, and online payment is not connected yet.

Clicking a piece in the shop opens a quick view. To show weight and purity there, add them to that piece's card in `index.html`, for example `<article class="card reveal" data-cat="bridal" data-weight="42 g" data-purity="22K">`.

**Gold rate:** open `gold-rate.js` each morning, change the date and the three prices, and save. An old rate is shown with its date, and after 3 days the strip asks people to call instead.

**WhatsApp:** the number is in `index.html`, in the line that starts `var WHATSAPP=`. Write the country code first, digits only.

Videos are in `assets/video/` (MP4 plus a still picture of the same name in WebP). The hero film is `hero-peacock` on computers and `hero-peacock-small` on phones and tablets. The five shop videos were made on this computer from the photos: only the camera, the light and the hanging earring move. To change a shop video, replace its two files. Each card's `data-piece` in `index.html` must match the shop card's name; the price comes from the shop card. The videos play one at a time. Three cards, spread along the row, are films with their own speaker button: `bride-film`, `bride-closeup` and `bride-story`. They have sound, which starts only when a visitor taps the speaker.

Colours: peacock blue is `--navy` (`#004E60`) at the top of the styles in `index.html`.

Instagram reels: the three players above the footer are in `index.html` under "your reels". To change one, replace the code after `/reel/` in both places. The post must be public. The customer reviews are in the section with `id="voice"`; use only real reviews. The photos beside them are in `assets/worn/` (AI-made models wearing the shop's pieces, not the customers).

On Netlify, `_headers` lets browsers keep pictures (the film for 30 days, others for 1 day), so a replaced picture with the same name can take that long to show for returning visitors.
