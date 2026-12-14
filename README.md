# Theme launch checklist

A manual test kit for reviewing a site before and after a theme change. Pick a site type, run the checks in a browser and export a report for the person fixing the issues.

**[Read the checklist](CHECKLIST.md)** · **[Download the kit](https://github.com/thememuse/theme-launch-checklist/archive/refs/heads/main.zip)**

## Run the offline tool

1. Extract the ZIP and open `index.html` in your browser. Everything runs in that file.
2. Enter a project name and a test setup such as “Mobile Safari, 375 px, staging”. Use a new tab for a second device.
3. Choose a site type and mark each task **Pass**, **Issue** or **N/A**. An untested item stays open. Add notes to issues.
4. Use **Show issues only** and **Print view / PDF** for a focused handoff. **Download full report** saves every task in the current site type as plain text, even with the filter on.

Shared tasks keep their results when you change site type. Export before changing devices, reloading or closing the page. Notes live in memory. The tool makes no network requests and has no analytics. Links in Field notes open external resources only when followed.

| Site type | Checks | Additional tasks beyond the 12 general checks |
| --- | ---: | --- |
| General | 12 | Layout, interaction and release checks |
| WordPress | 16 | Editor parity, menus, demo cleanup and fallback templates |
| Publication | 19 | WordPress plus article navigation, archives and sharing |
| Store | 15 | Variants, cart updates and product discovery |
| Services | 15 | Scope, inquiries and scheduling |

## Example issue

> At 375 px on the appointment page, open the service menu and select “Schedule a consultation”. The sticky header covers the form heading. The heading and first field should both be visible after navigation.

Use a staging site and synthetic details when testing forms or carts. Keep credentials, personal information and private links out of reports. These checks complement automated tests and require human judgment.

## Further reading

- [Choosing a layout with realistic content](https://thememuse.com/showcase/)
- [Testing WordPress theme speed](https://thememuse.com/wordpress-theme-speed-optimization-complete-2026-guide/)

Maintained by [ThemeMuse](https://thememuse.com/).
