# Small Kitchen Espresso

Home espresso for small kitchens, judged by real dimensions. Live site: https://small-kitchen-espresso.pages.dev/ (Cloudflare Pages, primary). Netlify is redirect/legacy only.

Pinterest and Instagram: @smallkitchenespresso

## Artifacts for Antigravity

Drive folder (anyone with link, viewer): https://drive.google.com/drive/folders/1gE3FjRJFWwHPuFjT5FN8oKGRETtGyJ0C

Subfolders: Reels, Mockups mascotte, Post Instagram, Pin Pinterest, Stories, Sito. Each contains a zip of that category (576 files total, deduplicated): Reels 221, Mockups mascotte 55, Post Instagram 59, Pin Pinterest 117, Stories 2, Sito 122.

## Project rules

- Dimensions are the slogan: measures must be perfect. Verify pixel height/width ratio and px/cm scale against real specs before showing any product image. Never stretch a product to fit a card or shelf. No anisotropic resize, uniform scale only.
- Reference set: counter 60cm deep x 120cm wide, shelf/cupboard underside 50cm above the counter, small white asterisk reference bottom-right: `* counter 60x120cm · shelf 50cm`. Dimensions also stated in post/article text.
- Same kitchen, camera, perspective and scale across cards. Products are concrete 3D objects faithful to the real model, grounded on the counter with contact shadows, comparisons side by side on the same counter at coherent real-height scale.
- Mascot D: terracotta espresso cup, thick golden crema, dot eyes, thin legs, sage saucer. Starts on saucer, jumps down and walks the counter without saucer, returns to saucer at the end. Pose/expression only where it functions in that slide/scene, reason per slide, never copied pattern. If a suitable pose is missing, ask for a new one instead of forcing it.
- Every pin/post/reel teaches something concrete with real numbers. Conversion path: pin/post/reel -> article on site -> Amazon buy link at end of article. No affiliate links on Pinterest/Instagram.
- Hashtags on Instagram only, never on Pinterest. Instagram captions contain the direct article URL before hashtags.
- Instagram: 1 strong content/day 18:15 Europe/London, explicit preview approval before publishing, silence is not approval. Daily Story on the most interesting article, clickable link sticker in a free zone never covering the mascot, linking directly to that article, never the homepage. Highlights per category built gradually: Start Here, Grinders, Machines, Comparisons, How-To, Budget, Gifts.
- Pinterest: 3 fresh pins/day 09:00/13:00/18:00 UK, deep link to the article, explicit saveable element on every pin. Engine so far: hot product/news plus a concrete number in the title, grind-chart/checklist as second pillar.
- Reel quality gate: honest score at least 8/10 in every category before publishing, calm British male voice, final summary/checklist card beautifully designed, one machine identity throughout, correct dial-in logic (fast+sour grind finer, slow+bitter grind coarser), extraction only from portafilter spouts, handle still.

## Structure

- `index.html` — the whole site, single file: hero, top picks, 26 guides with deep links `#guide/<article-id>`, spec sheets for 50 products (27 grinders, 23 machines) with brand filters, Amazon CTAs with disclosure.
- Deploy: Cloudflare Pages project `small-kitchen-espresso`, single dashboard upload of `index.html`, verify live after every deploy. Do not use chunked uploads.
