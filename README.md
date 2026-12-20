# AMNI Workshop

Website for [amniworkshop.com](https://amniworkshop.com).

This repo is the workshop homepage. It currently lists the published projects and links out to each one.

## Projects

| Project | App | About |
|---|---|---|
| Label Lab | [/phomemo-m02-label-lab/app/](https://amniworkshop.github.io/phomemo-m02-label-lab/app/) (browser), plus desktop downloads | [Project site](https://amniworkshop.github.io/phomemo-m02-label-lab/) · [Repo](https://github.com/amniworkshop/phomemo-m02-label-lab) |
| Merry Labelmaker | [/merry-labelmaker/app/](https://amniworkshop.github.io/merry-labelmaker/app/) (browser) | [Project site](https://amniworkshop.github.io/merry-labelmaker/) · [Repo](https://github.com/amniworkshop/merry-labelmaker) |

Each project publishes its own site from its own repo. When a project changes what it stores or sends, update its section in `privacy.html` too.

## Local preview

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8080
```

Then visit `http://127.0.0.1:8080/`.

## Add a project

Copy a screenshot into `images/`, then add another `<article class="project">` block in `index.html`.

## Publishing

The GitHub repo should be `amniworkshop/amniworkshop.github.io` so GitHub Pages can serve it as the account site. After Pages is on:

1. In the repo Pages settings, set the custom domain to `amniworkshop.com`.
2. At Namecheap, replace the parking records with GitHub Pages DNS:
   - Four `A` records on `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` on `www` pointing to `amniworkshop.github.io`
3. Turn on Enforce HTTPS once GitHub finishes issuing the certificate.
