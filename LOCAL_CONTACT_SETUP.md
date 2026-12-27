# Private Contact Setup (No Personal Data Stored in Repo)

Phone and email are intentionally **not** stored in this repository so they are never indexed by Google or scraped from GitHub.

Instead, you can show them **only inside your own browser** (using `localStorage`), or via a gitignored local file.

---

## Option A — On the Live Site (`https://portfolio.apoorvabhishek.com`)

Uses your browser's own `localStorage`. Nothing is sent to any server or visible to anyone else (incognito, other browsers, visitors, and Google stay clean).

### Add or re-add (after clearing browser cache / on a new device)
1. Open **`https://portfolio.apoorvabhishek.com/#setup`** in your browser.
2. Enter your phone number and email when prompted.
3. `#setup` is removed from the address bar automatically, and all 3 contact cards appear right away.

*(Alternative — DevTools Console one-liner):*
```js
localStorage.setItem('private_contact', JSON.stringify({ phone: '+91-0000000000', email: 'you@example.com' }));
location.reload();
```

### Remove from your browser
Open **`https://portfolio.apoorvabhishek.com/#clear`**.

*(Note: clearing browser site data/cache wipes `localStorage`; Chrome and Safari keep separate copies.)*

---

## Option B — Local File (`file://` / `localhost`)

Create a gitignored file named `private-contact.js` next to `index.html` (already listed in `.gitignore`):

```js
// LOCAL ONLY — never commit or push.
window.PRIVATE_CONTACT = {
    phone: "+91-0000000000",
    phoneHref: "+910000000000",
    email: "you@example.com"
};
```

When you open `index.html` via `file://`, `localhost`, or `127.0.0.1`, it loads `private-contact.js` automatically if `localStorage` is empty.
