# Packaging notes — 六智堂 · Life Roundtable

Date: 2026-11-27. Status: ready to upload to GitHub today, free, no payment needed yet.

## What is in this package

- `README.md` — bilingual (Chinese first, then English): what it is, six mentors + Kangbo group, host flow with the 7 settings, how to use, example questions, disclaimer (finance discussion is not investment advice, no buy/sell advice).
- `LICENSE` — MIT.
- `skill/SKILL.md` — the roundtable skill, copied unchanged from `~/workspace/custom-skills/six-mentors-roundtable/SKILL.md`. Title is already “Life Roundtable 人生研讨室”, app name already “六智堂 · Life Roundtable”.
- No mentor quotes are presented as verbatim in this package. Popular quotes with uncertain sources are marked as attributed / paraphrased, per the skill's own rules.

## What still needs the user (to list it today)

1. **GitHub account / login** — the user creates (or uses) a GitHub account and creates a new public repository, e.g. `life-roundtable` (repo name is the user's choice; the display name stays 六智堂 · Life Roundtable).
2. **Upload these files** — upload the contents of this folder to the repo (or push with git). No build step, no server, no cost: GitHub Free hosts public repos at $0.
3. **Check the README renders** — open the repo page once and confirm the Chinese/English README reads cleanly.
4. **Web demo is separate** — the hexagon web page (mentor portraits, Chinese/English toggle) is a Muse web artifact, slug `liu-ren-zhi-nang-tuan-sheng-ping-yu-yan-tao-shi`; an avatar + bilingual edit was still running when this package was made. It is NOT in this folder. Add a link to it in the README only after that edit finishes and the user approves the page.

## Pricing — NOT set, NOT done

- No final price has been set. No Polar / Gumroad / Lemon Squeezy / Stripe account has been created. Nothing has been pushed to GitHub.
- User's idea (2026-11-27): charge **$1 or $2 per sale** as a low entry price.

### Pricing math — why $1–$2 is thin (read before choosing)

Polar and Lemon Squeezy both charge roughly **5% + $0.50 per sale** (processing included):

| Sale price | Fee (5% + $0.50) | Seller keeps | Kept share |
|---|---|---|---|
| $1 | $0.55 | **about $0.45** | ~45% |
| $2 | $0.60 | **about $1.40** | ~70% |
| $5 | $0.75 | **about $4.25** | ~85% |

- The fixed $0.50 eats a large share at $1–$2: on a $1 sale more than half goes to fees; on a $2 sale about 30% does.
- $1–$2 is workable as a low entry price (easy yes, more buyers, good for a first listing), but the net per sale is thin — it only pays off on volume.
- A $5 option keeps much more per sale (about $4.25 vs about $1.40 at $2). One option for later: keep $1–$2 as the entry/free-trial tier and add a $5 tier (e.g. with the web demo / updates) once the page is finished.
- Upfront cost is still $0 either way: GitHub is free, Polar/Lemon Squeezy take their cut only per sale. Do not pay anything in advance to list.

## Not in this package (deliberately)

- No price, no payment link, no Polar/Gumroad account.
- No GitHub repo created, no push made — that step needs the user's GitHub login.
- No mentor portrait images — portraits come from the user's Douyin screenshot and the web artifact; do not ship that screenshot (it carries Douyin UI overlays) as product art.
