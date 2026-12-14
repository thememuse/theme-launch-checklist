# Theme launch checklist

Choose Layout, Interaction and Release for every review. Add WordPress, Publishing, Store or Services when relevant. Check off a task after testing it. Record issues with a page, viewport, reproduction steps and expected behavior.

## Layout

- [ ] **Try the longest title** Use a two-line menu label and an 85-character headline at 320 px. Check that the next action stays visible and no text overlaps.
- [ ] **Swap the hero image** Try one portrait photo and one landscape photo. Check the focal point on a narrow phone and on a wide screen.
- [ ] **Enlarge the text** At 200% zoom, open the navigation and reach the last item. Look for clipped labels, offscreen controls and horizontal scrolling.
- [ ] **Remove optional content** Preview a page without a featured image or excerpt. Check for a blank panel, broken image or empty link.

## Interaction

- [ ] **Complete a task by keyboard** Use Tab and Shift+Tab to open a menu and follow a link. Check the focus ring, logical order and focus after closing the menu.
- [ ] **Test the sticky header** On a phone, follow an in-page link and open the on-screen keyboard. Keep headings, labels and submit controls clear of overlays.
- [ ] **Check reduced motion** Enable reduced motion on your device, reload and try the same task. Check that important text appears without waiting for an animation.
- [ ] **Recover from an error** On staging, leave a required field blank. Find its error without relying on color and confirm that valid entries survive the correction.

## WordPress

- [ ] **Compare the editor and the front end** Preview a page with a wide image, nested list, caption and button. Compare editor spacing with the signed-out page.
- [ ] **Check menu assignments** Open the header and footer on a post, page and archive. Test each primary menu destination and check that no menu points to the demo site.
- [ ] **Replace sample content** Search the staging site for example addresses, placeholder pages and demo images. Check links in buttons and reusable blocks as well as body copy.
- [ ] **Test the fallback templates** Open a search with no results and a missing URL. Check the recovery links and confirm the missing page returns HTTP 404.

## Publishing

- [ ] **Read a real article** Open a long post on a phone. Follow the byline and category, then return and check that headings and captions remain readable.
- [ ] **Browse older work** Find a post beyond the first archive page. Open it and return using Back. Confirm you can resume browsing where you left off.
- [ ] **Check a shared link** Inspect the page title, description and social image. Make sure they describe the individual article and use its intended public URL.

## Store

- [ ] **Change a product option** On a test product, switch between two variants and an unavailable option. Verify the image, price, stock message and selected option agree.
- [ ] **Edit a test cart** Use a sandbox store. Update a quantity, remove a line and return to the catalog. Check totals and the empty state. Do not place a live order.
- [ ] **Find an item two ways** Find one item through a category and again through search. Compare price, availability and product name across both routes.

## Services

- [ ] **Find a service from the homepage** Ask someone to find what is included, where the service is offered and how to make an inquiry. Record the first label they hesitate over.
- [ ] **Try a test inquiry** Use a staging form with a test inbox. Verify the confirmation, reply address and selected service. Use synthetic details.
- [ ] **Check scheduling details** If booking is available, check the time zone, duration and cancellation instructions before the final step. Avoid reserving a real appointment.

## Release

- [ ] **Compare a cold page load** Compare three cold loads before and after the theme change on the same page, device and network. Record the median LCP for each and note any new layout shift.
- [ ] **Verify the public URL** After launch, open the final URL signed out. Confirm HTTP 200, the intended canonical and index settings, and check that staging remains private.
- [ ] **Record the fallback plan** Name the person responsible for restoring the previous theme and verify the backup on staging. Record what would trigger a rollback.
- [ ] **Retest the cached page** Open a fresh browser session after cache refresh. Check that navigation, images and styles match the approved preview on mobile and desktop.
