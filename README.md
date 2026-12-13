# Legal pages

Public privacy policy and account deletion pages (English and French) for the
personal finance app, served by GitHub Pages from `main`.

- `en/privacy.html`, `fr/privacy.html`: privacy policy
- `en/delete-account.html`, `fr/delete-account.html`: delete your account (Google Play requirement)

Placeholders:

- `[APP_NAME]`: the final app name. Replace everywhere with
  `grep -rl '\[APP_NAME\]' . | xargs sed -i 's/\[APP_NAME\]/NewName/g'`
- `[FILL: ...]`: legal details Martin fills in (name, NIF, address, email, date).
  They are highlighted in yellow on the live pages until filled.

The app repository is private; this repository holds only these pages.
