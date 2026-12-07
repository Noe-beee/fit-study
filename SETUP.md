# Fit study: setup

The study runs as one web page (`index.html`, hosted free on GitHub Pages) that sends answers and photos to a
Google Sheet and a Drive folder in **bradley.noelani@gmail.com** through a small Google Apps Script
(`apps_script/Code.gs`). Participants never sign in.

```
participant ──> index.html (GitHub Pages) ──> Apps Script web app ──> Sheet (answers) + Drive folder (photos)
                 ?pid=…  for part 2      <──  lists for that pid   <──  "lists" tab (filled by the researcher)
```

- Part 1: `https://noe-beee.github.io/fit-study/`
- Part 2: `https://noe-beee.github.io/fit-study/?pid=<code>` (the code is created at part 1)
- Test mode, nothing is sent: add `?demo` (part 1) or `?demo&part=2` (part 2 with example shirts)
- Try-on part: `https://noe-beee.github.io/fit-study/tryon.html?pid=<code>` (a separate page, `tryon.html`; test mode:
  `tryon.html?demo`). See [Try-on part](#try-on-part-tryonhtml) below.

## 1. Google Sheet and script (about 10 minutes)

1. Signed in as **bradley.noelani@gmail.com**, create a new Google Sheet, e.g. "Fit study data".
2. **Extensions → Apps Script.** Delete the example code, paste all of `apps_script/Code.gs`, save.
3. Back in the Sheet, reload the page. A **Study** menu appears. Choose **Study → Set up tabs and photo folder**.
   Google asks for permission (Sheets, Drive, Gmail): allow it. On "Google hasn't verified this app", choose
   *Advanced → Go to … (unsafe)*: it's your own script.
   This creates the tabs `part1`, `contacts`, `participants`, `lists`, `part2`, `screenouts` and the Drive folder
   "Fit study photos".

## 2. Publish the script as a web app

1. In the Apps Script editor: **Deploy → New deployment → type: Web app**.
2. *Execute as:* **Me**. *Who has access:* **Anyone**. Deploy.
3. Copy the **Web app URL** (ends in `/exec`).
4. Paste it into `index.html`, at the top of the script: `API: "https://script.google.com/macros/s/…/exec"`.

After a later change to `Code.gs`: **Deploy → Manage deployments → ✏️ → Version: New version → Deploy**. The URL stays
the same.

## 3. GitHub Pages (personal account Noe-beee only)

1. A **public** repository `fit-study` under **Noe-beee**, containing `index.html` (and this folder's other files).
   It holds only the page code; no participant data is ever in the repository.
2. Repository **Settings → Pages → Deploy from a branch → main / (root)**.
3. After a minute the page is at `https://noe-beee.github.io/fit-study/`.

## 4. Test before the pilot

1. Open the page with `?demo` on your phone and click through both parts.
2. Do one real part 1 yourself (without `?demo`). Check: a row in `part1`, your e-mail only in `contacts`, a row in
   `participants` with a pid and order, the photos in "Fit study photos", and a notification e-mail.
3. Fill `lists` for your pid (step 5), open `…/?pid=<your pid>`, complete part 2, and check the `part2` row.
4. Delete your test rows and photos before the pilot.

## 5. Each participant

1. **Notification e-mail** "New part 1 submission: <pid>".
2. **Lists** (thesis project, `tools/study_participant.py`, about 10–15 minutes per participant, run with Claude):
   - `prepare <pid>`: fetches the measurements and photos from this Sheet and Drive (tool key), runs intake and the
     five frozen AI label rounds (subagents); add `--rotate-flat 90` if the flat lay is sideways;
   - `rerank <pid>`: re-ranker candidates, then the one re-ranker run (subagent, Opus);
   - `export <pid>`: both lists, written straight into the `lists` tab (10 `model` + 10 `popularity` rows; refused if
     the pid already has lists unless `--replace`, and once part 2 is done). Also saved as `lists_<pid>.tsv`.

   One-time: `study_participant.py key` stores a tool key in the Mac keychain and copies it; in the Sheet choose
   **Study → Set tool key** and paste it. The key is never written to a file or to this repository.
3. Select the participant's row in `participants` and choose **Study → Send part 2 link to the selected participant**.
   The e-mail text is shown for confirmation before it is sent (edit it at the top of `Code.gs`).
4. After the features are checked: **Study → Delete photos of the selected participant**, then empty the Drive trash.
5. Part 2 answers arrive in `part2`, with `list_A_source` / `list_B_source` already filled in.

## 6. What is stored where

| What | Where | When it goes |
|---|---|---|
| Answers (no name, no e-mail) | `part1`, `part2` tabs | kept for the thesis |
| E-mail address | `contacts` tab only | delete after the study (and try-on contact) |
| Photos | Drive folder "Fit study photos" | deleted after the features are checked |
| Screen-outs | `screenouts` tab: reason and date only | kept for the participant flow diagram |

The page shrinks photos to 2000 px and re-encodes them, which also drops their metadata (e.g. location). It loads no
third-party fonts or trackers. iPhone HEIC photos that the browser can't open (Chrome, Firefox, Android) are
converted in the browser by `vendor/heic-to.js` (heic-to 1.6.6, a build of libheif, LGPL-3.0), served from this site and loaded only when needed. Shirt images load from the shop's image server.

## Variables

Part 1: `consent`, `elig_*`, `width_cm`, `length_cm`, `size_label`, `worn_way`, `shop_url`, `ref_fit` (1–7),
`ref_fit_desc`, `ref_price`, `age`, `height_cm`, `size_usual`, `fit_pref`, `spend`,
`online_items`, `online_returns`, `rank_<aspect>` (1–3), `why_like`, `photos`, timings `t_<screen>_s`, `t_total_s`,
`device`.

Part 2, per list L = A/B: `tick_L` (positions 1–10, "; "-separated), `chosen_L` (position), `chosen_L_product`,
`colourhid_L`, `zooms_L` (how often a photo was enlarged), `h1_L_1..3`, `h2_L` (single item, 1 = very unlikely … 7 = very likely), `h3_L_1..3`, `h4_L_1` (return
likelihood, 1 = very unlikely … 7 = very likely), `h4_L_2` (would also order a second size: bracketing, 1 = very unlikely … 7 = very likely) (all 1–7, raw; in analysis H1 items 2–3 and H3 item 1 are
reverse-scored; the two H4 items are reported separately), `barrier_L` ("; "-separated; "none" when left blank), `barrier_other_L` (text, only when Other is ticked), `fam_brand_L`, `fam_seen_L`; then `pref_fit`, `pref_overall`, `why_list`,
`other`, `tryon`, timings, `device`, plus `order`, `list_A_source`, `list_B_source` added by the script.

## Sending the similar tops (v1.3+, D56)

Participants who answer "Yes, please send them" in part 2 get their model list by e-mail. In the **participants** tab,
select the row → **Study → Send similar tops to the selected participant**. The script checks that part 2 is done and
the answer was yes (`send_links`, copied from part2), takes the 10 model rows with their `url` from the lists tab
(header `url` needed), shows the full e-mail, sends it on Yes and records `tops_sent_at`. The e-mail text is
`TOPS_MAIL_BODY` at the top of `Code.gs`.

## Try-on part (`tryon.html`)

A separate page, so `index.html` (parts 1 and 2, frozen instrument) is not touched. It uses the same Sheet and the
same web app. Items and wording: `docs/TRYON_DESIGN_DRAFT.md`.

```
participants tab ──(Study → Prepare try-on)──> tryon_setup tab ──(Study → Send try-on link)──> e-mail with
tryon.html?pid=…  ──> page shows that participant's two chosen tops as Top 1 / Top 2 ──> answers in the tryon tab
```

**One-time, to switch it on**

1. Put `tryon.html` next to `index.html` in the `fit-study` repository (GitHub Pages).
2. Paste the current `apps_script/Code.gs` into the Apps Script editor and publish a **new version**
   (Deploy → Manage deployments → ✏️ → Version: New version → Deploy). The URL stays the same. Reload the Sheet: the
   **Study** menu has two new entries. The `tryon_setup` and `tryon` tabs are created the first time they are used.
3. Test: open `tryon.html?demo` on your phone and click through.

**Each try-on participant**

1. In `participants`, select the row → **Study → Prepare try-on for the selected participant**. The script takes the
   two tops chosen in part 2 (`chosen_A_product`, `chosen_B_product`), looks them up in `lists`, puts them in random
   order as Top 1 / Top 2 and writes one row in `tryon_setup`: for each top its list (`top1_source`, `top2_source`),
   product id, brand, name, price, shop link and image links. It refuses if part 2 is not done, if a row already
   exists, or if the same top was chosen from both lists; it asks first if the participant did not answer "Yes, please
   contact me".
2. Order both tops (shop links are in the row) in her usual size from part 1, shown in the row as `size_usual`
   (`ref_size_label` is the label of her reference top, for information). Fill in `size_top1`, `size_top2` and, as you go, `ordered_at`,
   `handed_over_at`, `substitution_note`. If a top is substituted (other colour), replace its image links in the row.
3. Hand the tops over, then select the row (in `tryon_setup` or `participants`) → **Study → Send try-on link to the
   selected participant**. The e-mail text is shown for confirmation before it is sent (edit `TRYON_MAIL_BODY` at
   the top of `Code.gs`). `link_sent_at` is filled in.
4. The answers arrive in the `tryon` tab; `done_at` and `kept` (e.g. "Top 2 (model)") are filled in `tryon_setup`,
   and you get a notification e-mail. The link then no longer works. Fill in `picked_up_at` and `returned_at`
   yourself.

The `participants` tab stays the overview of the whole study, one row per person: next to the part 1 and part 2
dates the script fills in `tryon_prepared_at`, `tryon_link_sent_at`, `tryon_at` (answers received) and `tryon_kept`.
The `tryon_setup` tab holds the try-on working details (which top is which, sizes, order, hand-over, pick-up).

The page never receives which list a top came from; the script adds `top1_source`, `top2_source`, the product ids,
the sizes ordered and `kept_source` to the answer row.

**Variables (`tryon` tab)**, n = 1 / 2 for Top 1 / Top 2: `consent`, `fit_habit`, `fit_ref_n` (fits like the reference,
1–7), `fit_like_n` (likes the fit, 1–7), `expect_n` (1 = much worse … 4 = as expected … 7 = much better), `diff_n`
(areas ticked, "; "-separated: `shoulders`, `chest`, `width`, `length`, `sleevelen`, `sleevew`, `neck`, `fabric`; or
`same`),
`size_n`, `buy_n` (1–7), `return_n` (1–7), `return_why_n` (only if `return_n` ≥ 5), `keep` (1 / 2), `keep_why`,
`keep_like`, `expect_diff`, timings `t_<screen>_s`, `t_total_s`, `instrument` (`tryon-v1`), `device`; added by the
script: `top1_source`, `top2_source`, `top1_product`, `top2_product`, `size_top1`, `size_top2`, `kept_source`.

