# Synergized Labs funnel: GHL custom code (Dr. Jaban)

There are four files. Each one is pasted into one **Custom Code** element on its own funnel step. Set that section to full width with 0 padding.

| Step | File | Suggested step path |
|---|---|---|
| Sales | `1-sales-page.html` | `/synergized-labs` |
| Order | `2-order-page.html` | `/synergized-labs-order` |
| Book your call | `3-book-call-page.html` | `/synergized-labs-book-call` |
| Thank you | `4-thank-you-page.html` | `/synergized-labs-thank-you` |

## Wiring
- **Sales page buttons** link to `/synergized-labs-order`. If your order step has a different path, find and replace it in the file.
- **Order form** (`2lPne60Bn9fLHdeWc0cT`): set its on-submit redirect to the book-call step.
- **Booking calendar** (`SK1IFH49JrBn3v7D8OgK`): set its confirmation redirect to the thank-you step.
- **Thank-you page button** links to `/synergized-labs-book-call`.

## Images to re-host before going live
The sales page borrows its product photos from Dr. Jess's draft site (`dje-bf-sales-draft.vercel.app`). Upload these to GHL Media and swap in the new URLs:
- `kit-flatlay.jpg` (2 places)
- `device.jpg`
- `kit-box.jpg`
- the 5 how-to photos in the step slideshow (`reel/1-place.jpg` … `reel/5-mail.jpg`; these are inside the script near the bottom)

The logo, headshot and videos load from Dr. Jaban's Webflow CDN. They keep working as long as those files stay in Webflow.
