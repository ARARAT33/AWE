# ARARAT33 / AWE — 52 Repository-ների տեխնիկական ուսումնասիրություն

> Ստուգման ամսաթիվ՝ 2026-12-05։ Աղբյուրներ՝ GitHub-ի 52 repository-ների metadata/default branch, recursive file trees, հասանելի README-ներ և ընտրված source/config/test/architecture ֆայլեր։ Սա static source review է, ոչ runtime certification. բոլոր 52 build/test suite-երը չեն գործարկվել։

## Ամփոփում և մեթոդ

52 Repository-ների ցուցակը հաստատվել է GitHub account-ի live repository listing-ից։ Յուրաքանչյուրի համար դիտվել է file tree-ն։ Հիմնական նախագծերի համար կարդացվել են README-ներ և ընտրված source/config/workflow/test ֆայլեր։ Դատարկ կամ միայն վերնագրային պահոցների դեպքում գործառույթ չի հորինվել։ AWEOS-ի recursive tree-ն մեծ լինելու պատճառով վերադարձվել է truncated, իսկ AWEOSdemo-ում առկա է մեծ monolithic dump և binary artifacts. այդ նախագծերի ամբողջ կոդի տողային աուդիտ չի կատարվել։

**Ինչը չի նշանակում այս զեկույցը.** Source file-ի առկայությունը չի ապացուցում feature-ի աշխատելը, CI workflow-ի առկայությունը չի ապացուցում վերջին run-ի pass լինելը, իսկ README-ի պնդումը անկախ ստուգման փոխարինող չէ։ Յուրաքանչյուր անորոշություն նշված է համապատասխան պրոֆիլում։

## Էկոհամակարգի քարտեզ

```text
ARARAT33
├─ AWE portal / education / tools
│  ├─ AWE, AWESchool*, PPPPSMSMS, ARMBooks, Mathbook
│  ├─ AWEAI, AiTeam, AI, CodeEditor, AWESearch
│  ├─ AWEOCR, AWEC, AWEFonts, AWELib
│  └─ A2Z, AWEARCHIVE, AWEArchiveDB, Exp, awelink
├─ OS / hardware
│  ├─ AWEOS (Linux-based OS)
│  ├─ AWE_OS_Cellkernel (Rust-first OS)
│  ├─ AWEGPT (historical prototype), AWEOSdemo
│  └─ AWEChip (RTL accelerator)
├─ Network / community
│  ├─ AWENET, AWENET2 (AWEp2P)
│  ├─ AWEP2PAWE (QR/WebRTC)
│  └─ Hayer (Matrix federation)
└─ Web products / games / management
   ├─ AWEGame, Zaropl, HELLO, History
   ├─ AWEWEBOS, AWEGIT, AWER
   └─ register_aweis
```

Սա տեխնիկական խմբավորում է ըստ կոդի կառուցվածքի, ոչ պարտադիր վերջնական ապրանքային հիերարխիա։

## 52 Repository-ների առանձին պրոֆիլներ

### 1. AWE

**Ուղղություն․** Կենտրոնական կայք  
**GitHub․** https://github.com/ARARAT33/AWE

Ստատիկ HTML/CSS/JS պորտալ է՝ գլխավոր էջ, արտադրանքներ, docs, Playground, School և repository directory։ Տեսանելի հիմնական էջերը հաստատում են կայքի իրական կառուցվածքը։

**Գտածոներ / սահմանափակումներ․** Արտադրանքի նկարագրությունները պետք է համընկնեն իրական deployed վիճակին, ոչ թե միայն UI խոստումներին։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել յուրաքանչյուր արտադրանքի վերջին ստուգման ամսաթիվ, source branch, live URL և CI ապացույց։

### 2. register_aweis

**Ուղղություն․** is-a.dev ենթադոմեյնի գրանցման ռեգիստր  
**GitHub․** https://github.com/ARARAT33/register_aweis

Upstream is-a.dev նախագծի գրանցման տվյալների/PR workflow-ի fork կամ կապված պահոց է։ Դոմեյնը հաստատվում է upstream review-ից հետո, DNS-ը կառավարվում է upstream automation-ով։

**Գտածոներ / սահմանափակումներ․** Սա ինքնուրույն DNS provider չէ․ ծառայության հասանելիությունը կախված է upstream կանոններից և DNSControl-ից։

**Առաջարկվող հաջորդ քայլ․** Հաստատել սեփական գրառումները, upstream sync-ը, PR checks-ը և ownership պահանջները։

### 3. AWEOSdemo

**Ուղղություն․** Խառը OS prototype և կոդի հավաքածու  
**GitHub․** https://github.com/ARARAT33/AWEOSdemo

Tree-ում կան մի քանի զուգահեռ OS source trees, C kernel modules, HAL, IPC, memory, security, build scripts, binary artifacts և 89 MB ALL_AWE_CODE dump։

**Գտածոներ / սահմանափակումներ․** Source-of-truth-ը պարզ չէ․ կրկնվող ծառերը և հնացած build artifacts-ը կարող են խառնել իրական տարբերակները։

**Առաջարկվող հաջորդ քայլ․** Ընտրել canonical source tree, տեղափոխել մեծ dump/artifact-ները release storage և ավելացնել reproducible build/test։

### 4. -AWEGPT

**Ուղղություն․** Անորոշ placeholder  
**GitHub․** https://github.com/ARARAT33/-AWEGPT

Միայն կարճ README և ALL_AWE_CODE.txt dump է երևում․ կառուցվածքային source tree չկա։

**Գտածոներ / սահմանափակումներ․** Dump-ի ծագումը, version-ը և պատկանելիությունը չեն հաստատվում։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել provenance, license, source tree կամ արխիվացնել։

### 5. AWEGPT

**Ուղղություն․** Պատմական Rust Cellkernel prototype  
**GitHub․** https://github.com/ARARAT33/AWEGPT

README-ն նկարագրում է cell-based OS, scheduler, IPC, memory, TCP/IP ուղղություն և AYUI։ Tree-ում կան Rust workspace, UI widgets, rendering/input/window modules, AI docs և Limine vendor code։

**Գտածոներ / սահմանափակումներ․** README-ում GUI, network, filesystem, virtual memory և userspace մասերը նշված են որպես չավարտված։ Հնարավոր overlap կա AWE_OS_Cellkernel-ի հետ։

**Առաջարկվող հաջորդ քայլ․** Նշել որպես պատմական prototype կամ պաշտոնական successor, համադրել իրական Cargo build/tests-ի հետ։

### 6. AWE_OS_Cellkernel

**Ուղղություն․** Ընթացիկ Rust-first OS/kernel  
**GitHub․** https://github.com/ARARAT33/AWE_OS_Cellkernel

Workspace-ը բաժանված է loader/boot protocol, kernel, services, runtime, tools և apps։ Կենտրոնում փոքր privileged CellKernel, capability security, x86_64 boot, paging, interrupts, scheduler, IPC, VirtIO, storage/network և AYUI են։

**Գտածոներ / սահմանափակումներ․** PROJECT_STATUS-ը հստակ ասում է՝ CR3 validation contract-ը դեռ CR3 activation, TLB invalidation կամ Ring 3 չէ։ Runtime evidence-ը պարտադիր է։

**Առաջարկվող հաջորդ քայլ․** Շարունակել ըստ PROJECT_STATUS/PRODUCT_READINESS, QEMU end-to-end, negative tests, fuzzing և reproducible release gates։

### 7. AWESTUDIO

**Ուղղություն․** Rust multi-platform Studio prototype  
**GitHub․** https://github.com/ARARAT33/AWESTUDIO

README-ն կարճ է, բայց ներքին tree-ն ունի Rust crate՝ admin, Android, Linux, Windows, web, emulator, IDE, identity, network, logging և tests մոդուլներով։

**Գտածոներ / սահմանափակումներ․** Root README-ն չի բացատրում build matrix-ը կամ որ մոդուլներն են իրական, որերը՝ stub։

**Առաջարկվող հաջորդ քայլ․** Ներքին README-ն դարձնել root README, ավելացնել platform matrix և integration tests։

### 8. AWECODE

**Ուղղություն․** Գրեթե դատարկ պահոց  
**GitHub․** https://github.com/ARARAT33/AWECODE

Tree-ում միայն .gitattributes է։ Source և README չկան։

**Գտածոներ / սահմանափակումներ․** Չի կարելի շփոթել CodeEditor-ի հետ կամ ներկայացնել որպես աշխատող editor։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել հստակ նպատակ/source կամ նշել placeholder։

### 9. CodeEditor

**Ուղղություն․** AI-assisted կոդի խմբագրիչ  
**GitHub․** https://github.com/ARARAT33/CodeEditor

Next.js/Monaco app է՝ local files, GitHub OAuth, lint/security scan/refactor, AI tools, terminal և live preview։ Կարդացվել են terminal և preview route-երը։

**Գտածոներ / սահմանափակումներ․** Terminal-ը allowlist-ից հետո shell-ով command է կատարում․ allowlist-ը sandbox չէ։ Path validation-ը պետք է ստուգել symlink և path-boundary դեպքերով։

**Առաջարկվող հաջորդ քայլ․** Փոխարինել shell execution-ը structured argv-ով, container sandbox-ով, resource/network limits-ով։ Preview path-ը canonicalize անել և ավելացնել security tests։

### 10. AWElinks

**Ուղղություն․** Անորոշ կարճ հղումների պահոց  
**GitHub․** https://github.com/ARARAT33/AWElinks

Միայն README վերնագիրն է բավարար չափով տեսանելի։ Չի կարելի նույնացնել awelink-ի հետ առանց հաստատման։

**Գտածոներ / սահմանափակումներ․** Գործառույթը և data model-ը չհաստատվեցին։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել schema/README կամ միավորել awelink-ի հետ միայն հաստատումից հետո։

### 11. 111

**Ուղղություն․** Թվային placeholder  
**GitHub․** https://github.com/ARARAT33/111

Միայն README վերնագիր, source tree չկա։

**Գտածոներ / սահմանափակումներ․** Նպատակը անհայտ է։

**Առաջարկվող հաջորդ քայլ․** Սահմանել lifecycle՝ ակտիվ, placeholder կամ archived։

### 12. PPPPSMSMS

**Ուղղություն․** Կրթական/քննական հավելված  
**GitHub․** https://github.com/ARARAT33/PPPPSMSMS

Next.js/React tree՝ lessons, exams, subject grid, language selector, TTS, export/import, profiles, settings, translation scripts և Prisma schema։ README-ն placeholder է։

**Գտածոներ / սահմանափակումներ․** Tree-ում կա .env և custom DB artifact․ պետք է ստուգել secret/data hygiene, auth և բովանդակության աղբյուրները։

**Առաջարկվող հաջորդ քայլ․** Գրել README, secrets-ը հանել/rotate անել, ավելացնել migrations, access-control և content provenance։

### 13. AWESchool4444

**Ուղղություն․** AI/կրթական workspace prototype  
**GitHub․** https://github.com/ARARAT33/AWESchool4444

Next.js app՝ AI chat/providers, code editor, lessons, messenger, settings և file export/import։ Կան 0-byte component-ներ, README-ն միայն placeholder է։

**Գտածոներ / սահմանափակումներ․** Դատարկ components-ը ցույց են տալիս կիսատ մասեր․ API settings-ի key exposure-ը պետք է ստուգել։

**Առաջարկվող հաջորդ քայլ․** Կազմել working/partial/empty feature matrix, փակել դատարկ routes-ը և ավելացնել auth/provider tests։

### 14. AWELib

**Ուղղություն․** AI Studio-ից գեներացված գրադարանային prototype  
**GitHub․** https://github.com/ARARAT33/AWELib

Փոքր README և մեկ մեծ HTML ֆայլ։ README-ն generic AI Studio scaffold է, ոչ թե հստակ գրադարանային architecture։

**Գտածոներ / սահմանափակումներ․** Տվյալների աղբյուրը, external scripts-ը և API key handling-ը չեն հաստատվել։

**Առաջարկվող հաջորդ քայլ․** Բաժանել source-ը, փաստաթղթավորել data model-ը, CSP և error states։

### 15. AWESchool2

**Ուղղություն․** Բազմալեզու ուսումնական app  
**GitHub․** https://github.com/ARARAT33/AWESchool2

Կան subjects, lessons, exams, guides, language selector, progress store և university book components։ README-ն պահանջում է Gemini API key։

**Գտածոներ / սահմանափակումներ․** Պետք է ստուգել՝ Gemini key-ը server-side է, թե client bundle-ում․ բովանդակության աղբյուրն ու translation quality-ն նույնպես։

**Առաջարկվող հաջորդ քայլ․** Key-ը պահել server-side, ավելացնել lesson schema, content sources և offline progress export։

### 16. AWEC

**Ուղղություն․** Desktop web crawler և Internet Archive uploader  
**GitHub․** https://github.com/ARARAT33/AWEC

Python desktop crawler՝ URL canonicalization/frontier, aiohttp fetcher, retry/backoff, per-host limits, robots/SSRF guard, WAF detection, state store և IA S3 upload։ Ընտրված fetcher և test files դիտվել են։

**Գտածոներ / սահմանափակումներ․** Պետք է պահել robots/authorization սահմանները և SSRF guard-ը։ Browser-like headers-ը չպետք է օգտագործվեն access control շրջանցելու համար։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել authorized scope, private IP SSRF tests, content size/type limits և credential lifecycle։

### 17. AWESchool

**Ուղղություն․** AI Teacher և code learning app  
**GitHub․** https://github.com/ARARAT33/AWESchool

React app՝ AiTeacher, CodeWorkspace, API key settings, Telegram P2P և translation dictionaries։ README-ն AI Studio scaffold է։

**Գտածոներ / սահմանափակումներ․** API key persistence-ը և Telegram P2P անվան իրական semantics-ը պետք է ստուգվեն․ անունը protocol proof չէ։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել architecture docs, key vault/server proxy, privacy tests և integration claims-ի ճշտում։

### 18. AWEGame

**Ուղղություն․** Browser games portal  
**GitHub․** https://github.com/ARARAT33/AWEGame

Default branch-ը Real է։ Կան index/catalog JS և առանձին մեծ game HTML-եր, service worker և verification images։

**Գտածոներ / սահմանափակումներ․** Մեծ inline խաղերը պետք է ստուգվեն CSP, iframe isolation, localStorage versioning և mobile UX տեսանկյունից։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել games manifest, per-game smoke tests, accessibility և save migration։

### 19. ARMBooks

**Ուղղություն․** Android դասագրքերի գրադարանի նկարագրություն  
**GitHub․** https://github.com/ARARAT33/ARMBooks

README-ն նկարագրում է պաշտոնական ՀՀ թվային դասագրքերի աղբյուրի վրա հիմնված Android reader, offline download և որոնում։ Tree-ում միայն README կա։

**Գտածոներ / սահմանափակումներ․** Այս պահոցում Android source/APK build ապացույց չկա․ սա ներկայումս փաստաթղթավորված գաղափար է։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել Android source, build config, official source links և offline cache policy։

### 20. AWEAI

**Ուղղություն․** Python AI engineering CLI  
**GitHub․** https://github.com/ARARAT33/AWEAI

Typer CLI՝ hardware detection, model registry/training, data engineering, provider adapters, RAG, watermarking, agents, device/infra և bulk commands։ README-ն հստակ նշում է՝ built-in model, GUI կամ server չկա։

**Գտածոներ / սահմանափակումներ․** Շատ լայն CLI surface, provider secrets և arbitrary device/infra commands-ը պահանջում են permission model։ Watermarking-ը ինքնին անջնջելի copyright proof չէ։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել command permission model, secret vault, plugin isolation, deterministic tests և benchmark evidence։

### 21. AWE_NEW

**Ուղղություն․** Placeholder  
**GitHub․** https://github.com/ARARAT33/AWE_NEW

README-ն միայն վերնագիր է, source tree-ը չի բացահայտում առանձին նախագիծ։

**Գտածոներ / սահմանափակումներ․** Կարող է կրկնօրինակել այլ AWE project-ի source-of-truth-ը։

**Առաջարկվող հաջորդ քայլ․** Նշել parent project-ը և նպատակը կամ արխիվացնել։

### 22. Zaropl

**Ուղղություն․** AWE_Forge static platform  
**GitHub․** https://github.com/ARARAT33/Zaropl

Single-file HTML/CSS/JS հարթակ՝ games, tools, terminal simulation, code sandbox, multilingual UI, localStorage dashboard և wiki docs։

**Գտածոներ / սահմանափակումներ․** Single-file architecture-ը բարդացնում է maintainability/security review-ը։ «Quantum terminal»-ը անվանում է, ոչ թե quantum computing evidence։

**Առաջարկվող հաջորդ քայլ․** Բաժանել modules, ավելացնել CSP, dependency inventory և terminal/game isolation tests։

### 23. Hellok

**Ուղղություն․** Դատարկ repository  
**GitHub․** https://github.com/ARARAT33/Hellok

GitHub-ը վերադարձնում է empty repository։ README/source չկա։

**Գտածոներ / սահմանափակումներ․** Ֆունկցիոնալությունը հնարավոր չէ գնահատել։

**Առաջարկվող հաջորդ քայլ․** Արխիվացնել կամ սահմանել նպատակ ու ավելացնել source։

### 24. AWEChip

**Ուղղություն․** 64-lane RTL accelerator  
**GitHub․** https://github.com/ARARAT33/AWEChip

Verilog 8×8 compute fabric՝ 64 SIMD lanes, 24-bit accumulators, MAC, bitwise ops, LFSR, delay, neuron և CFAR detector։ Կան cocotb tests և Tiny Tapeout IHP flow։

**Գտածոներ / սահմանափակումներ․** RTL commit-ը fabrication acceptance չէ․ synthesis, timing, GDS, precheck և gate-level verification առանձին ապացույցներ են։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել timing/overflow spec, simulation/synthesis artifacts և hardware acceptance matrix։

### 25. AWEARCHIVE

**Ուղղություն․** AWELIB archive catalog և admin API  
**GitHub․** https://github.com/ARARAT33/AWEARCHIVE

Cloudflare Pages Functions + GitHub JSON storage։ Հանրային catalog, private admin signed session, server-side GitHub writes և analytics։ Admin route-ի validation/auth code-ը դիտվել է։

**Գտածոներ / սահմանափակումներ․** IP/user-agent analytics-ը անձնական տվյալ է։ Secrets-ը միայն encrypted Cloudflare Secrets-ում։ Concurrent writes և CSRF/origin protection-ը պետք է ստուգվեն։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել retention/privacy controls, CSRF/origin validation, rate limits, audit log և optimistic concurrency։

### 26. AWEArchiveDB

**Ուղղություն․** JSON data repository  
**GitHub․** https://github.com/ARARAT33/AWEArchiveDB

Կան A2Z/archive/history/pagehistory և games JSON datasets․ այլ նախագծեր հղվում են որպես canonical data source։

**Գտածոներ / սահմանափակումներ․** Schema enforcement, duplicate IDs, concurrent writes և ամբողջ JSON ֆայլի rewrite-ը հիմնական ռիսկերն են։

**Առաջարկվող հաջորդ քայլ․** Յուրաքանչյուր dataset-ի JSON Schema, CI validation, versioning, backup և partitioning։

### 27. Exp

**Ուղղություն․** AWEEXP open-source project publishing  
**GitHub․** https://github.com/ARARAT33/Exp

Static frontend՝ project list/detail, policy և submission UI։ README-ն սահմանում է open-source, file-count և prohibited content rules։

**Գտածոներ / սահմանափակումներ․** Frontend-only source-ը չի ապացուցում upload/review/storage workflow-ի backend-ը։ Որոշ module stubs փոքր են։

**Առաջարկվող հաջորդ քայլ․** Փաստաթղթավորել submission endpoint, moderation, artifact hosting, abuse report և validation։

### 28. A2Z

**Ուղղություն․** Գաղափարների հանրային արխիվ  
**GitHub․** https://github.com/ARARAT33/A2Z

Static UI-ն կարդում է AWEArchiveDB canonical JSON-ը։ Publish գործողության ժամանակ Pages Function-ը վավերացնում է submission-ը և GitHub API-ով append անում։ Կա Idea Lab։

**Գտածոներ / սահմանափակումներ․** Rate limit KV binding-ի բացակայության դեպքում IP limits չեն կիրառվում։ Anonymous submissions պահանջում են abuse/copyright review։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել deployment gate KV binding-ի համար, schema validation, spam controls և concurrent append tests։

### 29. AWENET

**Ուղղություն․** AWEp2P decentralized network  
**GitHub․** https://github.com/ARARAT33/AWENET

Մեծ Rust core՝ identity/security, discovery/routing, storage/replication/repair, node services, messenger, namespaces, Store, ONECOIN/founder economy և product facade։ Կարդացվել են core module exports և product data structures։

**Գտածոներ / սահմանափակումներ․** Մոդուլների առկայությունը չի ապացուցում independent-node interoperability։ Encryption flag, replication, settlement և founder authority պահանջում են threat model/property tests։

**Առաջարկվող հաջորդ քայլ․** Երկու անկախ node end-to-end tests, crypto review, storage repair tests, ledger invariants և permission matrix։

### 30. AWEP2PAWE

**Ուղղություն․** QR/WebRTC serverless P2P messenger  
**GitHub․** https://github.com/ARARAT33/AWEP2PAWE

Static browser app․ երկու QR exchange-ով SDP/ICE out-of-band փոխանցում, WebRTC DataChannel, ephemeral ECDH և in-memory sessions։ Browser smoke test կա։

**Գտածոներ / սահմանափակումներ․** NAT/firewall-ը կարող է արգելել ուղիղ կապը առանց TURN-ի։ Security code-ը պետք է համեմատվի։ Crypto design-ը պահանջում է անկախ review։

**Առաջարկվող հաջորդ քայլ․** Երկու իրական սարքի tests, malformed/expired QR, file backpressure և key lifecycle review։

### 31. AI

**Ուղղություն․** Node.js agent/runtime prototype  
**GitHub․** https://github.com/ARARAT33/AI

Tree-ում կան server variants, agent, task engine, providers, council, artifacts, history, backup, supervisor, tools և public UI։ README չկա։

**Գտածոներ / սահմանափակումներ․** Auth, task isolation, model secrets, tool permission և persistence semantics-ը ամբողջությամբ չեն հաստատվել։

**Առաջարկվող հաջորդ քայլ․** Գրել README/threat model, per-task sandbox, tool allowlist, audit, timeout և provider secret handling։

### 32. AWEOS

**Ուղղություն․** Linux-based bootable OS և AYUI desktop  
**GitHub․** https://github.com/ARARAT33/AWEOS

Մեծ repo՝ Linux kernel source, Limine boot, AYUI desktop, installer, AOSIN package formats, updater, utilities և CI։ README-ն նշում է AYUI default desktop և GNOME secondary profile։ Recursive tree-ն truncated էր։

**Գտածոներ / սահմանափակումներ․** Չի կատարվել ամբողջ Linux upstream source-ի տողային audit։ Տարբեր է Rust-first AWE_OS_Cellkernel-ից։ Boot/image/install/package trust-ը պետք է հաստատել CI artifacts-ով։

**Առաջարկվող հաջորդ քայլ․** Պահել Linux read-only invariant, reproducible ISO, QEMU install/upgrade/rollback tests, signed packages և SBOM։

### 33. HELLO

**Ուղղություն․** Seed-based էջերի գեներատոր  
**GitHub․** https://github.com/ARARAT33/HELLO

Static GitHub Pages ծրագիր՝ deterministic seed-based thematic pages և client-side layouts։

**Գտածոներ / սահմանափակումներ․** Նույն seed-ի համար արդյունքը պետք է կայուն լինի browser-ների միջև։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել seed versioning, shareable URLs և reproducibility tests։

### 34. History

**Ուղղություն․** Static history website  
**GitHub․** https://github.com/ARARAT33/History

HTML/CSS/JS կայք՝ continents/states, peoples, images, videos, documents, search, sources և GeoJSON։ Backend/database չկա։

**Գտածոներ / սահմանափակումներ․** Պատմական փաստերի աղբյուրները, քարտեզների ժամանակային սահմանները և media licenses-ը պետք է փաստաթղթավորվեն։

**Առաջարկվող հաջորդ քայլ․** Յուրաքանչյուր փաստին կցել աղբյուր/ամսաթիվ/լիցենզիա, version անել GeoJSON-ը և ավելացնել search tests։

### 35. awelink

**Ուղղություն․** Static short-link registry  
**GitHub․** https://github.com/ARARAT33/awelink

GitHub Pages redirects + registry.json mapping։ Նոր հղում ավելացնում է միայն write permission ունեցողը՝ registry փոփոխելով։

**Գտածոներ / սահմանափակումներ․** Open redirect, reserved slug, duplicate key և deployment delay ռիսկեր։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել URL validation script, reserved slug tests և rollback guide։

### 36. aweone

**Ուղղություն․** Դատարկ repository  
**GitHub․** https://github.com/ARARAT33/aweone

GitHub-ը հայտնում է empty repository։ Չի կարելի նույնացնել AWENET-ի aweone.pages.dev հիշատակումների հետ առանց deployment mapping-ի։

**Գտածոներ / սահմանափակումներ․** Source/deployment relationship-ը անհայտ է։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել canonical source/deployment info կամ արխիվացնել։

### 37. AWEOSWEB

**Ուղղություն․** Դատարկ repository  
**GitHub․** https://github.com/ARARAT33/AWEOSWEB

GitHub-ը հայտնում է empty repository։ Չպետք է շփոթել source-ով առկա AWEWEBOS-ի հետ։

**Գտածոներ / սահմանափակումներ․** Գործառույթը հաստատված չէ։

**Առաջարկվող հաջորդ քայլ․** Նշել նպատակը կամ արխիվացնել։

### 38. AWEWEBOS

**Ուղղություն․** Browser-based local-first Web OS  
**GitHub․** https://github.com/ARARAT33/AWEWEBOS

Մեծ HTML/JS desktop shell՝ windows, taskbar, file workspace, apps, PWA և Tauri wrapper։ Optional Node backend-ը user-owned device-ից publish/search է անում, default loopback-only։

**Գտածոներ / սահմանափակումներ․** Սա browser sandbox է, ոչ bootable OS։ Remote/LAN backend exposure-ը պահանջում է auth/CORS/SSRF/path security review։

**Առաջարկվող հաջորդ քայլ․** Պահել loopback default, strict CORS/origin, SSRF-safe peer fetch, file quotas և backend security tests։

### 39. AWEGIT

**Ուղղություն․** NEXUS cloud suite prototype  
**GitHub․** https://github.com/ARARAT33/AWEGIT

Express/TypeScript API, React/Vite dashboard և standalone HTML console։ Projects/tasks CRUD, Kanban, telemetry mock և JWT demo login։ README-ն նշում է in-memory store։

**Գտածոներ / սահմանափակումներ․** Source-ում կա default JWT secret և demo login։ GET route-երը բաց են, mutating auth-ը demo-grade է։

**Առաջարկվող հաջորդ քայլ․** Հեռացնել default secrets, իրական auth/roles, persistent DB, audit logs և API tests։

### 40. AWENET2

**Ուղղություն․** AWEp2P architecture iteration  
**GitHub․** https://github.com/ARARAT33/AWENET2

README-ն սահմանում է product facade, identity/security, discovery/routing, authenticated transport, content-addressed storage, replication/repair, namespace, Store, Messenger և desktop runtime։

**Գտածոներ / սահմանափակումներ․** AWENET-ի հետ canonical relationship-ը հստակ չէ։ README-ն զգուշացնում է՝ UI/source module-ը production proof չէ։

**Առաջարկվող հաջորդ քայլ․** Սահմանել canonical repo կամ տարբերակման կանոն, իրական two-node acceptance և clean install tests։

### 41. aweocr

**Ուղղություն․** Browser-first OCR/document workspace  
**GitHub․** https://github.com/ARARAT33/aweocr

Static app՝ PDF/image/text viewing, Tesseract OCR, DOCX/XLSX preview CDN-ով, translation և export։ README-ն մանրամասնում է file-size/device limits։

**Գտածոներ / սահմանափակումներ․** Auto language detection-ը heuristic է, Word export-ը կարող է լինել HTML .doc ոչ OOXML .docx, translation endpoint-ը unofficial է։

**Առաջարկվող հաջորդ քայլ․** UI-ում ճիշտ նշել export format-ը, large PDF tests, privacy disclosures և CDN failure handling։

### 42. awemcp

**Ուղղություն․** Blogger MCP Bridge  
**GitHub․** https://github.com/ARARAT33/awemcp

Node.js Streamable HTTP MCP server՝ Google OAuth 2.0, Blogger API v3, AES-GCM token encryption, bearer secret և post tools։ Publish/delete պահանջում են explicit confirmation։

**Գտածոներ / սահմանափակումներ․** GitHub-ում source ունենալը deployment չէ։ MCP bearer token-ը հզոր credential է, encryption key loss-ը կկոտրի saved grants-ը։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել Google sandbox tests, token rotation, audit, rate limits և destructive action review։

### 43. AWESearch

**Ուղղություն․** Local file + web search  
**GitHub․** https://github.com/ARARAT33/AWESearch

Vite/React web app՝ user-selected file indexing, IndexedDB, text extraction և relevance scoring։ Tauri shell-ն ունի bounded recursive folder scan։ Web search-ը բացում է provider tab։

**Գտածոներ / սահմանափակումներ․** Native SQLite FTS5, background watchers, OCR, archive indexing, ASL runtime և signed installers դեռ TODO են՝ ըստ README-ի։

**Առաջարկվող հաջորդ քայլ․** Պահել explicit local permissions, private backup warnings, native platform tests և accurate feature claims։

### 44. -

**Ուղղություն․** Դատարկ անանուն repository  
**GitHub․** https://github.com/ARARAT33/-

Empty repository, միայն գծիկ անվանում։

**Գտածոներ / սահմանափակումներ․** Նպատակը և source-ը բացակայում են։

**Առաջարկվող հաջորդ քայլ․** Արխիվացնել կամ ավելացնել project identity։

### 45. Hayer

**Ուղղություն․** Matrix federation social platform  
**GitHub․** https://github.com/ARARAT33/Hayer

Static frontend + Matrix homeserver model, ինչպես նաև Node/Express backend tree՝ auth, profiles, communities, nodes, storage, notifications, age verification և security middleware։

**Գտածոներ / սահմանափակումներ․** README-ն նշում է՝ file upload, client E2EE, calls և SDK adapter wiring դեռ ամբողջական չեն։ Homeserver registration/retention-ը արտաքին է։

**Առաջարկվող հաջորդ քայլ․** Ավարտել SDK UI wiring, multi-homeserver E2E, E2EE threat model, upload scanning և privacy retention։

### 46. AWER

**Ուղղություն․** Owner-only read-only infrastructure dashboard  
**GitHub․** https://github.com/ARARAT33/AWER

Vercel app՝ Google OIDC/PKCE, signed HttpOnly sessions և GitHub/Cloudflare/Vercel/Render/Supabase/Neon read-only checks։ README-ն բացառում է provisioning/command execution։

**Գտածոներ / սահմանափակումներ․** Read-only invariant-ը կարևոր է։ Ստուգել OAuth state, provider token scopes, session rotation և secret redaction։

**Առաջարկվող հաջորդ քայլ․** Պահել read-only scope, provider contract tests, token revocation և audit events։

### 47. AiTeam

**Ուղղություն․** Cloudflare multi-agent workforce  
**GitHub․** https://github.com/ARARAT33/AiTeam

Pages Functions + D1 + scheduler Worker։ Owner-only GitHub OAuth, encrypted model keys, quota-aware providers, Director/Worker/QA, task events, memory, chat, files, skills, MCP registry և audit log։

**Գտածոներ / սահմանափակումներ․** README-ն բացահայտ ասում է՝ սա text workflow է, ոչ arbitrary browser/desktop automation կամ autonomous deployment։ Encryption key rotation-ը պետք է պլանավորել։

**Առաջարկվող հաջորդ քայլ․** D1 migration tests, tool approvals, prompt-injection defenses, task isolation, scheduler idempotency և key backup/rotation։

### 48. Mathbook

**Ուղղություն․** Մաթեմատիկայի PDF թարգմանության studio  
**GitHub․** https://github.com/ARARAT33/Mathbook

Next.js app՝ PDF page extraction, Gemini translation, page/section validation, batch translator, page comparison և book export։ Repo-ում կա Galitsky PDF և translated JSON։

**Գտածոներ / սահմանափակումներ․** Prompt-ը չի երաշխավորում մաթեմատիկական ճշտություն։ Gemini key-ը server-side պետք է մնա։ PDF redistribution rights-ը ստուգել։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել equation diff, page-level source refs, translation regression tests և export validation։

### 49. awefonts

**Ուղղություն․** Static font library և local pixel studio  
**GitHub․** https://github.com/ARARAT33/awefonts

No backend/Workers/Functions/database/login. Google Fonts-ը մատուցում է ֆայլերը, browser studio-ն localStorage-ով պահում drafts և export անում TTF։ Static hosting-ը public upload չի ընդունում։

**Գտածոներ / սահմանափակումներ․** Catalog index-ը font binary չէ․ commercial license-ը պետք է ստուգել upstream family-ով։ CSS embed endpoint mapping-ը smoke-test անել։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել per-font license metadata, API/CSS embed tests և script/language coverage audit։

### 50. Awefontslib

**Ուղղություն․** AI Studio scaffold font library անվան տակ  
**GitHub․** https://github.com/ARARAT33/Awefontslib

README-ն generic Google AI Studio scaffold է՝ Node.js և GEMINI_API_KEY։ Չի կարելի նույնացնել awefonts static catalog-ի հետ։

**Գտածոներ / սահմանափակումներ․** Իրական font-library functionality-ն չի հաստատվել README-ով։

**Առաջարկվող հաջորդ քայլ․** Ուսումնասիրել app source, data source, key exposure, font licensing և relationship-ը awefonts-ի հետ։

### 51. Patmutyun-nax

**Ուղղություն․** Հայոց պատմության թվային գրադարան/CMS  
**GitHub․** https://github.com/ARARAT33/Patmutyun-nax

Cloudflare Pages, Worker API, D1 content tables և նախատեսված R2 bucket։ Admin-ը կառավարում է library/archive/quotes/UI settings և JSON backup։ Worker code-ում կա PBKDF2 password hash և session table։

**Գտածոներ / սահմանափակումներ․** R2 upload-ը պահանջում է իրական binding։ Worker CORS default-ը լայն է․ origin/CSRF և admin routes-ը պետք է ամբողջությամբ ստուգվեն։

**Առաջարկվող հաջորդ քայլ․** Ավելացնել origin allowlist, CSRF, R2 content validation, admin audit log, migrations և backup restore tests։

### 52. AWECYBERSEARCH

**Ուղղություն․** Local-first defensive cybersecurity  
**GitHub․** https://github.com/ARARAT33/AWECYBERSEARCH

Python Windows/Linux read-only posture checks, integrity baselines, Defender/SSH/firewall/service/process inventory, JSON reports, loopback dashboard և initial signed fleet policy/RBAC foundations։

**Գտածոներ / սահմանափակումներ․** README-ն նշում է early development, ոչ antivirus/EDR/certified product։ Production control plane, enrollment UI, persistent fleet DB և native installers դեռ չկան։

**Առաջարկվող հաջորդ քայլ․** Պահել read-only default, explicit authorization, per-device keys, policy expiry/version tests և Windows/Linux validation matrix։

## Միջնախագծային կարևոր տարբերակումներ

### OS
AWEOS-ը Linux kernel-ի վրա հիմնված bootable OS է՝ AYUI desktop և AOSIN package system։ AWE_OS_Cellkernel-ը առանձին Rust-first kernel/OS track է՝ loader, privileged kernel, services, AWOSA runtime և native apps։ AWEGPT-ը պատմական prototype է, իսկ AWEOSdemo-ն՝ խառը source/dump հավաքածու։ Սրանք մեկ kernel/build համարել չի կարելի առանց integration proof-ի։

### Ցանց
AWENET և AWENET2-ը AWEp2P ուղղության երկու repository են։ AWEP2PAWE-ն առանձին static QR/WebRTC messenger է։ Hayer-ը Matrix federation է։ Պետք է հստակեցնել protocol boundaries և իրական interoperability-ն։

### AI
AWEAI-ն Python CLI toolkit է, AiTeam-ը Cloudflare/D1 multi-agent workspace, AI-ն Node.js agent prototype, իսկ CodeEditor-ը AI-assisted developer tool։ Նրանց provider credentials-ը, tool permissions-ը և execution sandbox-ը տարբեր են։

### Կրթություն
AWESchool, AWESchool2, AWESchool4444 և PPPPSMSMS-ը տարբեր codebase-ներ են և տարբեր maturity ունեն։ ARMBooks-ը README-ով ներկայացված Android գաղափար է, Mathbook-ը՝ PDF/Gemini translation studio։ Պետք է վերահսկել բովանդակության աղբյուրները, հեղինակային իրավունքը և մաթեմատիկական ճշտությունը։

## Ընդհանուր անվտանգության առաջնահերթություններ

1. Secrets՝ API keys, OAuth secrets, GitHub tokens և encryption keys պահել միայն secret manager-ում։ Գտնված .env կամ DB artifacts-ը ստուգել, անհրաժեշտության դեպքում rotate անել։
2. Shell execution՝ CodeEditor-ի terminal-ը պահանջում է container isolation, structured argv, network/resource controls և auth։ Allowlist-ը sandbox չէ։
3. Authentication՝ demo JWT/default secrets-ը production-ում չօգտագործել։ Mutation routes-ը պարտադիր պետք է authorize լինեն, ունենան CSRF/origin checks և audit trail։
4. P2P/crypto՝ identity, encryption, NAT traversal և end-to-end security-ը տարբեր խնդիրներ են։ Պահանջվում է անկախ protocol review։
5. Data governance՝ analytics IP/user-agent, educational data, archive submissions և chat attachments պահանջում են privacy notice, retention, export/delete և backup policy։
6. Reproducible builds՝ lockfiles, pinned actions, SBOM, clean-machine tests և versioned artifacts։
7. Product claims՝ «production-ready», «secure», «P2P», «AI-powered» և «OS» պնդումները կապել կոնկրետ test evidence-ի հետ։
8. Placeholder cleanup՝ դատարկ/վերնագրային repositories-ին տալ lifecycle որոշում, որպեսզի դրանք չներկայացվեն որպես գործող արտադրանք։

## Առաջարկվող հերթականություն

| Փուլ | Նախագծեր | Պատճառ |
|---|---|---|
| P0 Անվտանգություն | CodeEditor, AWENET, AWE_OS_Cellkernel, AWEOS, Hayer, AiTeam, AWECYBERSEARCH | Shell, kernel, network, identity, admin և agent permissions |
| P1 Runtime proof | AWENET/AWENET2, AWE_OS_Cellkernel, AWEOS, AWEP2PAWE, Hayer, AWEChip | Multi-node, boot, crypto և hardware evidence |
| P2 Product hardening | AWE, AWEFonts, AWEOCR, AWESearch, Mathbook, Patmutyun-nax, AWEARCHIVE, A2Z | User-facing reliability, privacy, accessibility |
| P3 Cleanup | -AWEGPT, AWECODE, AWElinks, 111, AWE_NEW, Hellok, aweone, AWEOSWEB, - | Empty/ambiguous repositories |

## Runtime audit-ի հաջորդ փուլ

- Գրանցել բոլոր repository-ների commit SHA-երը և branch-երը audit snapshot-ում։
- Յուրաքանչյուր runnable project-ի build/test հրամանները գործարկել clean environment-ում։
- Կարդալ վերջին GitHub Actions run-երի արդյունքները, ոչ միայն workflow YAML-ը։
- Ստուգել live deployment-ները HTTP/TLS/redirect/console/mobile մակարդակով։
- Security-sensitive նախագծերի համար dependency audit, secret scan, threat model և negative tests։
- Արդյունքներին կցել run ID, commit SHA, timestamp և artifacts։

**Եզրակացություն․** 52 պահոցները կազմում են մի քանի առանձին տեխնոլոգիական ուղղություն։ Հիմա ամենակարևոր քայլը դրանք արհեստականորեն միավորելը չէ, այլ source-of-truth-ը, maturity-ն, անվտանգության սահմանները և փոխգործունակության պայմանագրերը հստակեցնելը։
