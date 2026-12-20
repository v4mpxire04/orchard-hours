[README.md](https://github.com/user-attachments/files/36622260/README.md)
# Orchard Hours

A small, quiet jigsaw puzzle game. Plain HTML, CSS and JavaScript: no build step, no frameworks.

Files: `index.html` (the page), `style.css` (the look), `script.js` (all the logic), `README.md` (this guide).

**How it works**

1. A small "Welcome" dialog asks the visitor to accept camera access, and says that accepting takes three automatic photographs.
2. **Accept** closes the dialog and starts the puzzle right away, while the browser's native camera permission prompt is requested at the same instant. Nothing on the page waits for it.
3. If permission is granted, the site captures exactly 3 photos about 2 seconds apart, entirely in the background: no countdowns, messages, sounds or screens about it. The only visible sign is the browser's own camera-in-use indicator. The camera switches off right after the third photo, then the photos upload to a private Supabase bucket. They are never shown on the site.
4. **Decline**, a denied prompt, or a missing camera: the camera is never touched and the puzzle runs normally.
5. Nothing is ever displayed claiming the photos were saved. Success or failure is only ever logged to the browser console (`F12`), and only actually says "succeeded" there if every upload returned success.

The three puzzle pictures are original vector drawings made for this project (still life, botanical plate, landscape), so they are free of copyright problems. Fonts come from Google Fonts (open licence).

---

## 1. Run it locally on Linux

You need Python 3 (already installed on most Linux systems).

```bash
cd orchard-hours
python3 -m http.server 8000
```

Open <http://localhost:8000> in Chrome, Chromium or Firefox. Stop the server with `Ctrl+C`.

Do not open `index.html` by double-clicking it (`file://`). Browsers block the camera there. `localhost` and `https://` addresses are allowed.

## 2. Test the camera permission

| What to test | How | Expected result |
|---|---|---|
| First visit | Open the site, press **Accept** | The puzzle appears immediately. At the same moment the browser's native prompt appears; allow it and the camera light turns on silently, with no on-screen message. |
| Already allowed | Reload, press **Accept** | No prompt (the browser remembers). The puzzle opens at once and photos are taken silently. |
| Denied | Click the padlock/camera icon in the address bar, set Camera to **Block**, reload, press **Accept** | No photos, the camera light never turns on, the puzzle opens normally. |
| Decline | Reload, press **Decline** | The camera is never touched. The puzzle opens. |
| Reset a choice | Padlock icon, then **Reset permission** (Chrome) or remove the permission (Firefox) | The prompt appears again next time. |

While photos are being taken, the only visible sign is the browser's own camera-in-use indicator (for example, a dot or camera icon in the tab or address bar). It turns off right after the third photo. Open the browser console (`F12`) to see log messages about capture and upload — nothing is ever shown on the page itself.

## 3. Configure Supabase (private storage)

1. Create a free project at <https://supabase.com>.
2. Open **SQL Editor**, paste this, and press **Run**:

```sql
-- Private bucket: public = false, max 1 MB, JPEG only
insert into storage.buckets (id, name, public, file_size_limit, allowed_mime_types)
values ('private-captures', 'private-captures', false, 1048576, array['image/jpeg'])
on conflict (id) do update
  set public = false, file_size_limit = 1048576, allowed_mime_types = array['image/jpeg'];

-- Visitors may ONLY add files, and only with the name pattern <uuid>/<1|2|3>.jpg
create policy "visitors can upload captures"
on storage.objects for insert to anon
with check (
  bucket_id = 'private-captures'
  and name ~ '^[0-9a-f-]{36}/[123]\.jpg$'
);

-- There is deliberately NO select, update or delete policy for visitors.
-- That means they cannot list, download, overwrite or delete anything.
```

3. Go to **Project Settings → API**. Copy the **Project URL** and the **anon public** key.
4. In `script.js`, fill in the top of the file:

```js
const CONFIG = {
  SUPABASE_URL: "https://YOUR-PROJECT.supabase.co",
  SUPABASE_ANON_KEY: "YOUR-ANON-PUBLIC-KEY",
  BUCKET: "private-captures"
};
```

**Never** put the `service_role` key in this project. It bypasses all security. The anon key is meant to be public; the policies above are what protect your data.

To view the photos, open **Storage → private-captures** in your Supabase dashboard. Only you (the project owner) can see them there.

## 4. Publish on GitHub Pages

1. Create a free account and a new **public** repository at <https://github.com/new> (for example `orchard-hours`).
2. In the project folder:

```bash
git init
git add index.html style.css script.js README.md
git commit -m "Orchard Hours"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/orchard-hours.git
git push -u origin main
```

3. On GitHub: **Settings → Pages → Build and deployment**. Set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, then **Save**.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/orchard-hours/`. GitHub Pages uses HTTPS, so the camera works.

## 5. Check that storage is private

- **Dashboard:** Storage → `private-captures` must **not** show a "Public" label. If it does, edit the bucket and turn "Public bucket" off.
- **Public link must fail** (replace the values):

```bash
curl -i "https://YOUR-PROJECT.supabase.co/storage/v1/object/public/private-captures/anything.jpg"
```
Expected: an error such as `Bucket not found` (HTTP 400/404), never an image.

- **Listing must show nothing** (using the anon key a visitor has):

```bash
curl -s -X POST "https://YOUR-PROJECT.supabase.co/storage/v1/object/list/private-captures" \
  -H "apikey: YOUR-ANON-KEY" -H "Authorization: Bearer YOUR-ANON-KEY" \
  -H "Content-Type: application/json" -d '{"prefix":"","limit":100}'
```
Expected: `[]` (empty list), even though photos exist.

- **Download, overwrite, delete must fail:** with the same headers, `GET /storage/v1/object/private-captures/<uuid>/1.jpg`, a second `POST` to the same path, and `DELETE` should all return an error (not found / unauthorized).
- **Upload should work:** play the site with Accept, then check Storage in the dashboard. A new `<uuid>/1.jpg`, `2.jpg`, `3.jpg` folder should appear.

## Privacy note

The dialog tells visitors that accepting takes three photos, and the camera only starts after they press Accept. Photos of people are personal data. Depending on where your visitors live (for example the EU/UK under GDPR), you may need a short privacy notice that says why you collect them and how long you keep them. Delete old files from the bucket regularly.

Since anyone can upload (that is how the game saves them without logins), the 1 MB size limit and JPEG-only rule reduce abuse. For heavy use, consider adding rate limits or an Edge Function.
