# AWE — ARARAT33 Technology Portal

**Հայերեն | English**

AWE is the central public-facing portal for the ARARAT33 technology ecosystem. This repository contains the static website source: HTML pages, shared CSS/JavaScript, product and repository catalogues, documentation, a browser playground, and a ten-lesson Armenian learning section.

AWE is a portal and documentation site. A page describing a product is not, by itself, proof that the product is complete or deployed. Check each linked repository, its current default branch, tests, release evidence, and live URL before treating a capability as production-ready.

## Հայերեն

AWE-ն ARARAT33 տեխնոլոգիական էկոհամակարգի կենտրոնական հանրային պորտալն է։ Այս պահոցում գտնվում են ստատիկ կայքի աղբյուրները՝ HTML էջերը, ընդհանուր CSS/JavaScript ֆայլերը, արտադրանքների և GitHub պահոցների կատալոգները, փաստաթղթերը, բրաուզերային փորձադաշտը և հայերեն 10 դասից բաղկացած ուսումնական բաժինը։

AWE-ն պորտալ և փաստաթղթավորման կայք է։ Արտադրանքի էջում որևէ հնարավորության նկարագրությունը ինքնին չի ապացուցում, որ այդ հնարավորությունն արդեն ավարտված է կամ տեղադրված։ Յուրաքանչյուր հնարավորության համար ստուգեք համապատասխան ռեպոն, հիմնական ճյուղը, թեստերը, թողարկման ապացույցները և գործող կայքի հղումը։

## Main pages / Հիմնական էջեր

| Path | Purpose (HY) | Purpose (EN) |
|---|---|---|
| `index.html` | Գլխավոր էջ․ ներկայացնում է AWE-ն և հիմնական ուղղությունները։ | Home page introducing AWE and its main areas. |
| `products.html` | Արտադրանքների և նախագծերի կատալոգ։ | Product and project catalogue. |
| `repositories.html` | ARARAT33 GitHub պահոցների տեղեկատու։ | Directory of ARARAT33 GitHub repositories. |
| `project.html` | Էկոհամակարգի նախագծերի և կապերի ներկայացում։ | Overview of ecosystem projects and relationships. |
| `docs.html` | Ընդհանուր տեխնիկական փաստաթղթերի էջ։ | Main technical documentation page. |
| `school.html` | Հայերեն 10 ուսումնական դաս՝ տեխնոլոգիաների և ծրագրավորման մասին։ | Ten Armenian lessons on technology and programming. |
| `playground.html` | Բրաուզերում HTML/CSS/JavaScript փորձարկելու միջավայր։ | In-browser HTML/CSS/JavaScript playground. |

## Source layout / Աղբյուրների կառուցվածք

- `assets/awe-global.css` — shared theme, layout utilities, and common visual rules / ընդհանուր թեմա, դասավորության գործիքներ և ոճեր։
- `assets/awe-global.js` — shared preferences and language/translation behavior / ընդհանուր նախընտրություններ և լեզվի/թարգմանության վարք։
- `assets/site.css`, `assets/site.js` — legacy/shared site presentation and navigation behavior / կայքի ընդհանուր ոճեր և նավիգացիա։
- `assets/visual-*.svg` — lightweight vector illustrations / վեկտորային պատկերազարդումներ։
- `products/` — individual product detail pages / առանձին արտադրանքների էջեր։
- `docs/projects/` — project-specific explanatory pages / նախագծերի առանձին բացատրական էջեր։
- `docs/repo-*.html` — repository profile pages / ռեպոների նկարագրական էջեր։
- `docs/site-*.html` — published-site profile pages / հրապարակված կայքերի նկարագրական էջեր։
- `DOC/` and `docs/` — architecture, audit, and supporting documentation / ճարտարապետական, աուդիտային և լրացուցիչ փաստաթղթեր։

## Learning section / Ուսումնական բաժին

Open [AWE School](school.html). The current page already contains ten lessons. The lesson navigation and progress indicator are part of that page; do not create a second competing curriculum without first checking the existing ten lessons.

Բացեք [AWE Դպրոցը](school.html)։ Էջն արդեն ներառում է տասը դաս։ Դասերի նավիգացիան և առաջընթացի ցուցիչը հենց այդ էջի մասերն են․ նախ ուսումնասիրեք գործող դասերը, նոր միայն ավելացրեք կամ փոխարինեք բովանդակությունը։

## Documentation / Փաստաթղթեր

- [Repository audit — Armenian](docs/REPOSITORY_AUDIT_HY.md): account-wide repository inventory and static-review findings.
- [Ecosystem architecture](DOC/ARARAT33_ECOSYSTEMS_ARCHITECTURE.md): ecosystem boundaries, principles, governance, and interoperability.
- [Documentation page](docs.html): browser-readable handbook.

## Accuracy and maintenance rules / Ճշտության և սպասարկման կանոններ

1. Separate implemented, partially implemented, planned, and unverified capabilities.
2. Do not publish secrets, API keys, private user data, or environment files.
3. Keep repository names, default branches, file paths, and links grounded in the live GitHub state.
4. For source explanations, document purpose, inputs, outputs, side effects, dependencies, and important line ranges in both Armenian and English.
5. Avoid inserting comments into minified, generated, vendored, lock, binary, or data files when doing so could break parsing or integrity. Use a companion line-by-line guide for those files.
6. Re-check links and run the project’s available validation before describing a change as verified.

## Accuracy note

This repository's website is primarily static HTML/CSS/JavaScript. Its pages may link to external services or other repositories. The existence of such a link does not mean that the external service is hosted by this repository.
