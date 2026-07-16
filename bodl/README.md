# BODL — Business On-Demand Library

The University of Toledo / Neff College front for everything the college offers beyond
the classroom. Static site — no backend, no database.

## ▶ Deploy (GitHub + Vercel only — NO Supabase needed)
1. Create a GitHub repo and upload this whole folder (keep the subfolders).
2. In Vercel: Add New → Project → import the repo.
3. Framework preset: "Other". No build command, no environment variables.
4. Deploy. Vercel serves index.html as the site root. Every push redeploys.

That's it. There is nothing to configure — no accounts, no keys, no Supabase.

## 📁 What's in here
| File | It is… | Free / Paid |
|------|--------|-------------|
| index.html            | Home — short landing, five audience tiles | — |
| credentials.html      | The 12 courses + skills track, enroll via Blackboard | PAID (gated) |
| undergraduate.html    | Sales & Marketing previews + program links | FREE |
| mba.html              | MBA preview + program link | FREE |
| highschool.html       | RISE camp + link to teacher page | FREE |
| teachers.html         | Teacher soft sign-in → classroom lessons | FREE |
| previews/             | The 3 preview courses (unnamed certs + CTAs) | FREE |
| assets/logo.svg       | Official UT logo | — |
| vercel.json           | Static hosting config | — |

## 🔗 Two links to set
- RISE tile (highschool.html) → currently https://rise-online-camp.vercel.app
- Blackboard program URL → set in credentials.html and highschool.html

## Notes
- Branded PROTOTYPE — hand to Marketing/Comms for brand sign-off before public launch.
  (Logo is real; the Power-to-Do footer is a faithful recreation, not the official asset.)
- The teacher sign-in is a soft, on-device gate. Real accounts / payment / credentialing
  is a separate Supabase build — deliberately NOT part of this deploy.
- RISE Into Business is its own separate project/deploy (it uses Supabase); this BODL
  directory just links out to it.
