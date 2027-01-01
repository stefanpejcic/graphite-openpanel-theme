# Graphite theme for OpenPanel

Graphite is a theme for the [OpenPanel](https://openpanel.com) user panel in the look of the new OpenAdmin: a dark frame around a calm page, a header with a drawing on every page, neutral grays and one green accent, light and dark.

![Domains page with the Graphite theme: dark menu and top bar, page header with a drawing, and the table of domains](screenshot.png)

By [Stefan Pejcic](https://pejcic.rs).

## Install

Needs OpenPanel 2.2.0 or newer.

As root:

```bash
git clone https://github.com/stefanpejcic/graphite-openpanel-theme /etc/openpanel/openpanel/templates/graphite
opencli config update template graphite
```

The second command restarts the panel. To go back to the default theme run `opencli config update template ""`.

## What it changes

- **Frame:** the menu and the top bar are dark in both modes, the page is a light or dark sheet inside them. Phones get a bar at the bottom.
- **Top bar:** the name of the page opens its other tabs, search opens with Ctrl K.
- **Page headers:** every page starts with its name, the main button and a drawing.
- **Dashboard:** says what needs attention first, then websites, usage and account. Tools is the second tab.
- **Notifications:** at the bottom right.
- **Login:** own pages for login, two-factor code and password reset.

The logo for dark backgrounds is used in the menu. If only the normal logo is set, it gets a light plate. The narrow menu shows the favicon or the first letter of the brand name.

## Files

- `base.html`, `partials/`: menu, top bar, search, bar for phones and notifications.
- `dashboard/`: dashboard and the upgrade page.
- `user/`: login, two-factor code, password reset and login history.
- `emails/`, `files/`, `manager/`, `php/`: pages that ask in the panel's own dialog instead of the browser's.
- `static/css/`, `static/js/`: the look of all other pages.
- `static/img/art/`: drawings on the page headers.

Every other page comes from the panel's built-in templates, so those keep following panel updates.
