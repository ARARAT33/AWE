# AWE — File Guide / Ֆայլերի ուղեցույց

**Scope / Շրջանակ:** This guide inventories every tracked file in the AWE repository at the commit where this guide was prepared. It describes file-level responsibility in Armenian and English. It is not a claim that every physical source line has already received an inline comment.

**Մեթոդ / Method:** HTML, CSS, JavaScript, SVG և Markdown ֆայլերը բացատրվում են առանձին ուղեկից փաստաթղթով, որպեսզի մեկնաբանությունները չփոխեն աշխատող կոդը։ Minified, generated, vendor, lock, binary և data ֆայլերի մեջ մեխանիկորեն մեկնաբանություններ չենք ավելացնում․ դա կարող է վնասել կառուցվածքը կամ ֆայլի ամբողջականությունը։ Յուրաքանչյուր ֆայլի տողային բացատրությունը պետք է ներառի տողի/տողերի միջակայքը, նպատակը, մուտքերը, ելքերը և կողմնակի ազդեցությունները։

**Important / Կարևոր:** `school.html`-ում արդեն առկա են 10 դասերը (lesson-1 … lesson-10). this guide does not create a duplicate curriculum. `AWEOS` repository itself is excluded from direct modification; catalogue references in AWE may remain informational.

## Inventory / Ցանկ (108 tracked files)

### `assets/awe-global.css`
- **HY:** Կայքի ընդհանուր ոճային համակարգը, թեմաները և ընդհանուր UI տարրերը։
- **EN:** Shared design system, themes, and common UI styles.
- **Git blob:** `4b9c1c982d28416ead0eed80dbfaa90fc303d3cf` · **Size:** 8179 bytes

### `assets/awe-global.js`
- **HY:** Ընդհանուր լեզվի/թարգմանության և օգտատիրոջ նախընտրությունների վարքը։
- **EN:** Shared language/translation integration and user preference behavior.
- **Git blob:** `68c1b98899d7f886741bb29f76495f37d34c0d60` · **Size:** 9968 bytes

### `assets/site.css`
- **HY:** Կայքի լրացուցիչ/նախորդ ոճային շերտը։
- **EN:** Additional or legacy site-wide styling layer.
- **Git blob:** `eadae330d2559f32192a5f95877298746676c80d` · **Size:** 8638 bytes

### `assets/site.js`
- **HY:** Թեմայի կոճակի, բջջային նավիգացիայի և ընդհանուր մենյուի իրադարձությունները։
- **EN:** Theme toggle, mobile navigation, and shared menu event handlers.
- **Git blob:** `750578569aee1d82968e836c47126996031a067b` · **Size:** 540 bytes

### `assets/visual-awe-core.svg`
- **HY:** Վեկտորային պատկերազարդում՝ օգտագործվում է պորտալի տեսողական ներկայացման մեջ։
- **EN:** Vector illustration used by the portal's visual presentation.
- **Git blob:** `489fb7bc3bb7101ce2672b16e4038696c3156c39` · **Size:** 872 bytes

### `assets/visual-future.svg`
- **HY:** Վեկտորային պատկերազարդում՝ օգտագործվում է պորտալի տեսողական ներկայացման մեջ։
- **EN:** Vector illustration used by the portal's visual presentation.
- **Git blob:** `50a841fd0c492123dcadb21a9a12287feb6c646d` · **Size:** 814 bytes

### `assets/visual-network.svg`
- **HY:** Վեկտորային պատկերազարդում՝ օգտագործվում է պորտալի տեսողական ներկայացման մեջ։
- **EN:** Vector illustration used by the portal's visual presentation.
- **Git blob:** `3002b60b31788ca5fa4873c846306e7b1d722569` · **Size:** 823 bytes

### `assets/visual-products.svg`
- **HY:** Վեկտորային պատկերազարդում՝ օգտագործվում է պորտալի տեսողական ներկայացման մեջ։
- **EN:** Vector illustration used by the portal's visual presentation.
- **Git blob:** `10da7b3c384db8f0a51ece30725689d5e2be8b4a` · **Size:** 920 bytes

### `DOC/ARARAT33_ECOSYSTEMS_ARCHITECTURE.md`
- **HY:** ARARAT33 էկոհամակարգերի ճարտարապետություն, սահմաններ, սկզբունքներ և փոխգործունակություն։
- **EN:** ARARAT33 ecosystem architecture, boundaries, principles, and interoperability.
- **Git blob:** `0f9771d2b42fac0996b46afb843f16f75e8e6d6a` · **Size:** 45964 bytes

### `docs.html`
- **HY:** Տեխնիկական ձեռնարկի և ընդհանուր փաստաթղթերի բրաուզերային էջը։
- **EN:** Browser-readable technical handbook and documentation landing page.
- **Git blob:** `3a299e9a317a94da3524c2a2364ce10807ffa339` · **Size:** 26648 bytes

### `docs/projects/awe-a2z.html`
- **HY:** awe-a2z նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for awe-a2z.
- **Git blob:** `bc3daa8293321f05f760ae30db247e6ab7d1c405` · **Size:** 5369 bytes

### `docs/projects/awe-os-cellkernel.html`
- **HY:** awe-os-cellkernel նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for awe-os-cellkernel.
- **Git blob:** `1ebf564c9821f1529c59d6633173592251c040a4` · **Size:** 5266 bytes

### `docs/projects/aweai.html`
- **HY:** aweai նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for aweai.
- **Git blob:** `080121abfe1bf32648a09bcd52852b61f7a3f654` · **Size:** 5316 bytes

### `docs/projects/awegame.html`
- **HY:** awegame նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for awegame.
- **Git blob:** `d38687da9267bcf3a0a541d60a4a7bc49cd07fdf` · **Size:** 5290 bytes

### `docs/projects/awelib-repo.html`
- **HY:** awelib-repo նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for awelib-repo.
- **Git blob:** `c7e3c80066b5f2068d79173fba824aea674c27ee` · **Size:** 5245 bytes

### `docs/projects/awelib.html`
- **HY:** awelib նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for awelib.
- **Git blob:** `f537b90c6c48ad483c2d9c44f7725202ad4e52ac` · **Size:** 5407 bytes

### `docs/projects/awelibrary.html`
- **HY:** awelibrary նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for awelibrary.
- **Git blob:** `253ab91ee58d02d8da09fd7f3827041a78e9d077` · **Size:** 5307 bytes

### `docs/projects/awelink.html`
- **HY:** awelink նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for awelink.
- **Git blob:** `e828d269f91928f80563ae40f7cddd6ab99d8b5e` · **Size:** 5359 bytes

### `docs/projects/awemcp.html`
- **HY:** awemcp նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for awemcp.
- **Git blob:** `e19be4b2e49efb3e0777d08fbbb5bae437f20834` · **Size:** 5521 bytes

### `docs/projects/awenet.html`
- **HY:** awenet նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for awenet.
- **Git blob:** `657ee9d98966a294dd517546f598679241d59caa` · **Size:** 5565 bytes

### `docs/projects/aweocr-repo.html`
- **HY:** aweocr-repo նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for aweocr-repo.
- **Git blob:** `e57f38438bb7978079f8d5c94e9e53d3092072a9` · **Size:** 5502 bytes

### `docs/projects/aweocr.html`
- **HY:** aweocr նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for aweocr.
- **Git blob:** `693bb714a754189bd2f17824a85b709b916ad80b` · **Size:** 5564 bytes

### `docs/projects/aweone.html`
- **HY:** aweone նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for aweone.
- **Git blob:** `f7766578828f251d321423e6567de75938d5f0b7` · **Size:** 5271 bytes

### `docs/projects/aweos-repo.html`
- **HY:** aweos-repo նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for aweos-repo.
- **Git blob:** `be39ef13f1b9c8239101a2b8a32c1011f64ff692` · **Size:** 5278 bytes

### `docs/projects/aweos.html`
- **HY:** aweos նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for aweos.
- **Git blob:** `0a52413dd0b48a2e60e7177f8a798d2bebe52e0d` · **Size:** 5405 bytes

### `docs/projects/awep2p-repo.html`
- **HY:** awep2p-repo նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for awep2p-repo.
- **Git blob:** `e1a288b4de8d26cb149d09100115b4e2822c26be` · **Size:** 5430 bytes

### `docs/projects/awep2p.html`
- **HY:** awep2p նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for awep2p.
- **Git blob:** `5b77259e12d5b89a4837bee82db09a41a3ed991c` · **Size:** 5581 bytes

### `docs/projects/awewebos.html`
- **HY:** awewebos նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for awewebos.
- **Git blob:** `aa71881b80c66ce5d76789ff5853b7c1bbe9eb11` · **Size:** 5347 bytes

### `docs/projects/exp-repo.html`
- **HY:** exp-repo նախագծի ընդլայնված նկարագրական էջը։
- **EN:** Expanded project profile page for exp-repo.
- **Git blob:** `1794e43345e01035aa4bad996ac22b413a9f4316` · **Size:** 5250 bytes

### `docs/repo-111.html`
- **HY:** 111 GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for 111, summarizing its purpose and structure.
- **Git blob:** `486bbd4b6dffa5d198bc9c3dc6ca68ccb736ac65` · **Size:** 4203 bytes

### `docs/repo-a2z.html`
- **HY:** a2z GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for a2z, summarizing its purpose and structure.
- **Git blob:** `e89c582985f5fccdfd36ec60fdaaa78a9d421944` · **Size:** 4182 bytes

### `docs/repo-ai.html`
- **HY:** ai GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for ai, summarizing its purpose and structure.
- **Git blob:** `b1d8503ba232238194dc38c1a4ab98fb6f7693ba` · **Size:** 4124 bytes

### `docs/repo-armbooks.html`
- **HY:** armbooks GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for armbooks, summarizing its purpose and structure.
- **Git blob:** `e89e36fa9a0a929ba2dcd416d6e9452e47356487` · **Size:** 4858 bytes

### `docs/repo-awe-new.html`
- **HY:** awe-new GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awe-new, summarizing its purpose and structure.
- **Git blob:** `45420033e286b8fd97b0d86682804dc21a809b21` · **Size:** 4213 bytes

### `docs/repo-awe-os-cellkernel.html`
- **HY:** awe-os-cellkernel GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awe-os-cellkernel, summarizing its purpose and structure.
- **Git blob:** `22487a21616abd4361acb4c2578c94d8b5ec322e` · **Size:** 4966 bytes

### `docs/repo-awe.html`
- **HY:** awe GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awe, summarizing its purpose and structure.
- **Git blob:** `3e19277cc476b0a8dc3bb8779a35f4276df4a1e5` · **Size:** 4882 bytes

### `docs/repo-aweai.html`
- **HY:** aweai GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for aweai, summarizing its purpose and structure.
- **Git blob:** `4aeb81472d8966730bf9631b3fd3cb1f90808f64` · **Size:** 4894 bytes

### `docs/repo-awearchive.html`
- **HY:** awearchive GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awearchive, summarizing its purpose and structure.
- **Git blob:** `48e5eeb867a4c91b962d5c87effcf306f79976b8` · **Size:** 4141 bytes

### `docs/repo-awearchivedb.html`
- **HY:** awearchivedb GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awearchivedb, summarizing its purpose and structure.
- **Git blob:** `c0be1de92b9d27cef26759abcb7c7dc8c50c3b4f` · **Size:** 4059 bytes

### `docs/repo-awec.html`
- **HY:** awec GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awec, summarizing its purpose and structure.
- **Git blob:** `c99ce4f511c6cb9e7577049edb364443308f3945` · **Size:** 4861 bytes

### `docs/repo-awechip.html`
- **HY:** awechip GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awechip, summarizing its purpose and structure.
- **Git blob:** `2cdd80e45ecb3868b844ac7cac0e7dfe2f625a29` · **Size:** 4252 bytes

### `docs/repo-awecode.html`
- **HY:** awecode GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awecode, summarizing its purpose and structure.
- **Git blob:** `44c4d4fd6360f6a399d360e35b5afed99fdbaa89` · **Size:** 4861 bytes

### `docs/repo-awegame.html`
- **HY:** awegame GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awegame, summarizing its purpose and structure.
- **Git blob:** `9f7492c94b27234ce05c03b45995d04329c43fd9` · **Size:** 4882 bytes

### `docs/repo-awegit.html`
- **HY:** awegit GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awegit, summarizing its purpose and structure.
- **Git blob:** `ba34146a622457b4ee58074854ef7673b27a5ecf` · **Size:** 3981 bytes

### `docs/repo-awegpt-private.html`
- **HY:** awegpt-private GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awegpt-private, summarizing its purpose and structure.
- **Git blob:** `1dedd9d99564639386b4441239d105be3322946d` · **Size:** 4008 bytes

### `docs/repo-awegpt.html`
- **HY:** awegpt GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awegpt, summarizing its purpose and structure.
- **Git blob:** `7d5a79378e7e8161a041abd06a09aad43aca3206` · **Size:** 4008 bytes

### `docs/repo-awelib.html`
- **HY:** awelib GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awelib, summarizing its purpose and structure.
- **Git blob:** `b2d5ae32910b63cd143786d455c1ad12c383506e` · **Size:** 4059 bytes

### `docs/repo-awelink.html`
- **HY:** awelink GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awelink, summarizing its purpose and structure.
- **Git blob:** `5ed738d3ec5463331b782c14b30fd259d0ee5ef8` · **Size:** 4069 bytes

### `docs/repo-awelinks.html`
- **HY:** awelinks GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awelinks, summarizing its purpose and structure.
- **Git blob:** `b80dc43fe78edafeb121e573479c356c3b952dbb` · **Size:** 4879 bytes

### `docs/repo-awemcp.html`
- **HY:** awemcp GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awemcp, summarizing its purpose and structure.
- **Git blob:** `a9c8ab102f08ec1984844c4672732ede131163bc` · **Size:** 3992 bytes

### `docs/repo-awenet.html`
- **HY:** awenet GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awenet, summarizing its purpose and structure.
- **Git blob:** `88da7617829e7a36fd619f478f608e8580ca0a5a` · **Size:** 4957 bytes

### `docs/repo-awenet2.html`
- **HY:** awenet2 GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awenet2, summarizing its purpose and structure.
- **Git blob:** `1ea8a8c299a4c041a6aea3ef936ad15d833c6488` · **Size:** 4246 bytes

### `docs/repo-aweocr.html`
- **HY:** aweocr GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for aweocr, summarizing its purpose and structure.
- **Git blob:** `e39f8828e4422ce10b62af3f05fea6f10b87d548` · **Size:** 4954 bytes

### `docs/repo-aweone-repository.html`
- **HY:** aweone-repository GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for aweone-repository, summarizing its purpose and structure.
- **Git blob:** `3893091e7ab8f48e790d97fa0ac218d1867d0f61` · **Size:** 4077 bytes

### `docs/repo-aweos.html`
- **HY:** aweos GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for aweos, summarizing its purpose and structure.
- **Git blob:** `1908a213123f5cd4cce60efe5415740b745b4396` · **Size:** 4936 bytes

### `docs/repo-aweosdemo.html`
- **HY:** aweosdemo GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for aweosdemo, summarizing its purpose and structure.
- **Git blob:** `54fa2ac8fb9bb6527888f878eb3cb67dc720488b` · **Size:** 4062 bytes

### `docs/repo-aweosweb.html`
- **HY:** aweosweb GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for aweosweb, summarizing its purpose and structure.
- **Git blob:** `edcbbd8f04085fae63a663c188d51ad48c1b9c7c` · **Size:** 3992 bytes

### `docs/repo-awep2p.html`
- **HY:** awep2p GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awep2p, summarizing its purpose and structure.
- **Git blob:** `f30848134e43aa310caa558a55a29825343406e0` · **Size:** 4942 bytes

### `docs/repo-awep2pawe.html`
- **HY:** awep2pawe GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awep2pawe, summarizing its purpose and structure.
- **Git blob:** `4f0fd35514f2e72d04363d08cdf05de22ca0e7cb` · **Size:** 4191 bytes

### `docs/repo-aweschool.html`
- **HY:** aweschool GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for aweschool, summarizing its purpose and structure.
- **Git blob:** `b5dbb094e36e7755d65d1f41582d84d0230b8bed` · **Size:** 4921 bytes

### `docs/repo-aweschool2.html`
- **HY:** aweschool2 GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for aweschool2, summarizing its purpose and structure.
- **Git blob:** `07d88815b17d8a967b6cdcd29ceda1f41a7f87e1` · **Size:** 4046 bytes

### `docs/repo-aweschool4444.html`
- **HY:** aweschool4444 GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for aweschool4444, summarizing its purpose and structure.
- **Git blob:** `d2c27d3eee5ebad130f48b05fa6882b90349e60c` · **Size:** 4201 bytes

### `docs/repo-awestudio.html`
- **HY:** awestudio GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awestudio, summarizing its purpose and structure.
- **Git blob:** `27a6f51473ce126a2193a0605b5dcfd196559676` · **Size:** 4891 bytes

### `docs/repo-awewebos.html`
- **HY:** awewebos GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for awewebos, summarizing its purpose and structure.
- **Git blob:** `df6e7f1e2b193940feec17f21bfb0d79b489834e` · **Size:** 4933 bytes

### `docs/repo-codeeditor.html`
- **HY:** codeeditor GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for codeeditor, summarizing its purpose and structure.
- **Git blob:** `bcca6bc5bc89bffa7b76f74e3716722c476e016f` · **Size:** 4936 bytes

### `docs/repo-exp.html`
- **HY:** exp GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for exp, summarizing its purpose and structure.
- **Git blob:** `2c25843b7e4dec612cc436c5b91e1eb03ca90bae` · **Size:** 4023 bytes

### `docs/repo-hello.html`
- **HY:** hello GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for hello, summarizing its purpose and structure.
- **Git blob:** `93941047b540efacc58b0b1896e77bd61540c464` · **Size:** 4008 bytes

### `docs/repo-hellok.html`
- **HY:** hellok GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for hellok, summarizing its purpose and structure.
- **Git blob:** `2b9faba3d1d4c1d848f9212ea4eb46dd7240fbb3` · **Size:** 4143 bytes

### `docs/repo-history.html`
- **HY:** history GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for history, summarizing its purpose and structure.
- **Git blob:** `aed8051c0f817b13e7aec4c7b22b59160315bcc4` · **Size:** 4084 bytes

### `docs/repo-ppppsmsms.html`
- **HY:** ppppsmsms GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for ppppsmsms, summarizing its purpose and structure.
- **Git blob:** `8f9b37e8e6ea0c8db5fdb9728be7b2283a21128e` · **Size:** 4107 bytes

### `docs/repo-register-aweis.html`
- **HY:** register-aweis GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for register-aweis, summarizing its purpose and structure.
- **Git blob:** `6ea7156d6beee9f02720b29778c5851dd641e2de` · **Size:** 4052 bytes

### `docs/repo-zaropl.html`
- **HY:** zaropl GitHub պահոցի պրոֆիլային էջը՝ նպատակի և կառուցվածքի ամփոփմամբ։
- **EN:** Repository profile page for zaropl, summarizing its purpose and structure.
- **Git blob:** `03d0a67028046036b1fc244e43d0e643e87e6a03` · **Size:** 4040 bytes

### `docs/REPOSITORY_AUDIT_HY.md`
- **HY:** GitHub պահոցների տեխնիկական աուդիտը՝ ուղղություններ, դիտարկումներ և սահմանափակումներ։
- **EN:** Technical repository audit with project areas, findings, and limitations.
- **Git blob:** `640f62b02723ecc2ae40e07607db7254e5ad2afa` · **Size:** 42997 bytes

### `docs/repository-audit.html`
- **HY:** Աուդիտի զեկույցի բրաուզերային տարբերակը։
- **EN:** Browser-rendered version of the repository audit.
- **Git blob:** `101c46b2159b15c07b215d577296e5c2772a91e3` · **Size:** 4756 bytes

### `docs/site-awe-a2z.html`
- **HY:** awe-a2z հրապարակված կայքի/ծառայության պրոֆիլային էջը։
- **EN:** Published website/service profile page for awe-a2z.
- **Git blob:** `53e345ba8adcd28dc2390a8128bb489010c0aceb` · **Size:** 4909 bytes

### `docs/site-awe-exp.html`
- **HY:** awe-exp հրապարակված կայքի/ծառայության պրոֆիլային էջը։
- **EN:** Published website/service profile page for awe-exp.
- **Git blob:** `10a9a87647f80297e41ad964e616c823f41776ae` · **Size:** 4923 bytes

### `docs/site-awegame.html`
- **HY:** awegame հրապարակված կայքի/ծառայության պրոֆիլային էջը։
- **EN:** Published website/service profile page for awegame.
- **Git blob:** `709c467ce0c370e8ae9bf8df621c51599adb254c` · **Size:** 3586 bytes

### `docs/site-awelib.html`
- **HY:** awelib հրապարակված կայքի/ծառայության պրոֆիլային էջը։
- **EN:** Published website/service profile page for awelib.
- **Git blob:** `3fcaa4d95243634095b487d15470086ce283886e` · **Size:** 3609 bytes

### `docs/site-awelibrary.html`
- **HY:** awelibrary հրապարակված կայքի/ծառայության պրոֆիլային էջը։
- **EN:** Published website/service profile page for awelibrary.
- **Git blob:** `6fe9b022565aef02b41cf57e942b8baaf5929362` · **Size:** 4919 bytes

### `docs/site-awelink.html`
- **HY:** awelink հրապարակված կայքի/ծառայության պրոֆիլային էջը։
- **EN:** Published website/service profile page for awelink.
- **Git blob:** `979d3c36a0a31b6ebe833b4d74b776b8e1909db6` · **Size:** 3598 bytes

### `docs/site-aweocr.html`
- **HY:** aweocr հրապարակված կայքի/ծառայության պրոֆիլային էջը։
- **EN:** Published website/service profile page for aweocr.
- **Git blob:** `62b688d4259a6c85a06ab301e42adfcf96183212` · **Size:** 3770 bytes

### `docs/site-aweone.html`
- **HY:** aweone հրապարակված կայքի/ծառայության պրոֆիլային էջը։
- **EN:** Published website/service profile page for aweone.
- **Git blob:** `e9b42e5636dffcfb97849f578e2d2a93a21c6beb` · **Size:** 4924 bytes

### `docs/site-aweos.html`
- **HY:** aweos հրապարակված կայքի/ծառայության պրոֆիլային էջը։
- **EN:** Published website/service profile page for aweos.
- **Git blob:** `f8b6578e9156a8fb582af54ea2289e56589c5a80` · **Size:** 3729 bytes

### `docs/site-awep2p.html`
- **HY:** awep2p հրապարակված կայքի/ծառայության պրոֆիլային էջը։
- **EN:** Published website/service profile page for awep2p.
- **Git blob:** `c566c3cfec1c194b58f12a22767bee3be3eb5f6a` · **Size:** 3803 bytes

### `docs/site-aweschool.html`
- **HY:** aweschool հրապարակված կայքի/ծառայության պրոֆիլային էջը։
- **EN:** Published website/service profile page for aweschool.
- **Git blob:** `a58c7e26c9f27e284480375aa49f4af74dd12b1f` · **Size:** 3779 bytes

### `index.html`
- **HY:** Գլխավոր էջի կառուցվածք, AWE-ի ներկայացում, նավիգացիա և գլխավոր բովանդակություն։
- **EN:** Home page structure, AWE introduction, navigation, and primary content.
- **Git blob:** `dc92a2ec1d7d0452b0b9d525e44a3034e6f4e098` · **Size:** 16566 bytes

### `playground.html`
- **HY:** Բրաուզերային HTML/CSS/JavaScript փորձադաշտի ինտերֆեյսը և գործառույթները։
- **EN:** Browser-based HTML/CSS/JavaScript playground interface and behavior.
- **Git blob:** `69d7d188f129cda9da78841c24ea7358971567ad` · **Size:** 17805 bytes

### `products.html`
- **HY:** Արտադրանքների ընդհանուր կատալոգն ու դրանց էջերի անցումները։
- **EN:** Product catalogue and links to individual product pages.
- **Git blob:** `df798bf4b792c3ed022b08bb7c3222459dd1d76f` · **Size:** 30815 bytes

### `products/a2z.html`
- **HY:** a2z նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for a2z, with overview and related links.
- **Git blob:** `888547ce1d5ca49f04f6ceaaba1e2eefe6374346` · **Size:** 3030 bytes

### `products/armbooks.html`
- **HY:** armbooks նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for armbooks, with overview and related links.
- **Git blob:** `8919c7681978c4667563e465f35e04788cfe203b` · **Size:** 3082 bytes

### `products/awe-library.html`
- **HY:** awe-library նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for awe-library, with overview and related links.
- **Git blob:** `64ae76dcf730e9814aa7a48e2003d4fe7e2078ae` · **Size:** 3072 bytes

### `products/awe-studio.html`
- **HY:** awe-studio նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for awe-studio, with overview and related links.
- **Git blob:** `62ed16be229e333241042d9b5094d610940d74d6` · **Size:** 3046 bytes

### `products/aweai.html`
- **HY:** aweai նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for aweai, with overview and related links.
- **Git blob:** `19cafd6ff913b59b9beaaccfe47fff864e135f16` · **Size:** 3111 bytes

### `products/awec.html`
- **HY:** awec նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for awec, with overview and related links.
- **Git blob:** `bd1524ed5672d3d47de8230e743546fc0b4a88d5` · **Size:** 3001 bytes

### `products/awechip.html`
- **HY:** awechip նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for awechip, with overview and related links.
- **Git blob:** `ace53df6bfa79d20175e056c3f0c16314031b217` · **Size:** 3064 bytes

### `products/awecode.html`
- **HY:** awecode նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for awecode, with overview and related links.
- **Git blob:** `edad6c75baa648e300175ecdb98d9367768294be` · **Size:** 3019 bytes

### `products/awegame.html`
- **HY:** awegame նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for awegame, with overview and related links.
- **Git blob:** `5bf404ef164034f1038da9694f9803d437cea183` · **Size:** 3041 bytes

### `products/awelinks.html`
- **HY:** awelinks նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for awelinks, with overview and related links.
- **Git blob:** `12052aa863babc9f3df90e3a29625c9eb8953dc8` · **Size:** 3010 bytes

### `products/aweos-cellkernel.html`
- **HY:** aweos-cellkernel նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for aweos-cellkernel, with overview and related links.
- **Git blob:** `811b5911dd6356ac7c1ba2d1208a7be94147f00e` · **Size:** 3108 bytes

### `products/aweos.html`
- **HY:** aweos նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for aweos, with overview and related links.
- **Git blob:** `de1971cd78ee9ab3fa35bea0ca2a13cae5ffc366` · **Size:** 3190 bytes

### `products/awep2p.html`
- **HY:** awep2p նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for awep2p, with overview and related links.
- **Git blob:** `951416ddd0c0521b9ca277be3d943c35b3620aed` · **Size:** 3115 bytes

### `products/codeeditor.html`
- **HY:** codeeditor նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for codeeditor, with overview and related links.
- **Git blob:** `5567d41321aecae8405cbd251d8cee6a5d66b193` · **Size:** 3090 bytes

### `products/register-aweis.html`
- **HY:** register-aweis նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for register-aweis, with overview and related links.
- **Git blob:** `8425c205fc946811e608a867c6180c50f6db8bc3` · **Size:** 3075 bytes

### `products/world-history-archive.html`
- **HY:** world-history-archive նախագծի առանձին արտադրանքի էջը՝ ներկայացում և համապատասխան հղումներ։
- **EN:** Individual product page for world-history-archive, with overview and related links.
- **Git blob:** `0e5ffe48ec68ece3a7da06f54a3dcd7fe1544c36` · **Size:** 3119 bytes

### `project.html`
- **HY:** Նախագծերի/էկոհամակարգերի ընդհանուր ներկայացում և նրանց կապերի բացատրություն։
- **EN:** Overview of projects/ecosystems and their relationships.
- **Git blob:** `727cbe862114b3032e0759a18c7b30ff8aeaa264` · **Size:** 39639 bytes

### `README.md`
- **HY:** Հայերեն՝ AWE պորտալի մեկնարկային ուղեցույց, հիմնական էջերի հղումներ և սպասարկման կանոններ։
- **EN:** English: Portal entry point, page links, and maintenance/accuracy rules.
- **Git blob:** `fc751e0695cf611e0eccf45c0a0fc3c872b48a0c` · **Size:** 6344 bytes

### `repositories.html`
- **HY:** GitHub պահոցների կատալոգը՝ անվանումներ, նկարագրություններ և համապատասխան էջերի հղումներ։
- **EN:** GitHub repository catalogue with names, summaries, and profile links.
- **Git blob:** `9f8bc78bde9d62f7928e0e2f887adc4263840ce4` · **Size:** 26913 bytes

### `school.html`
- **HY:** AWE School-ի հայերեն ուսումնական էջը․ 10 դաս, դասերի նավիգացիա և առաջընթաց։
- **EN:** Armenian AWE School page: ten lessons, lesson navigation, and progress UI.
- **Git blob:** `89d2490818a249acd962ab2ddf343bdafa0b0e07` · **Size:** 55817 bytes

## Line-by-line documentation status / Տող առ տող փաստաթղթավորման կարգավիճակ

This file establishes the complete file inventory and bilingual file-level purpose. Detailed line-by-line commentary is a separate, staged deliverable: it must be produced from the current source contents, not guessed from filenames. For each source file, the companion entry should map physical line ranges to behavior and explain non-obvious statements in both languages. Large minified files should first be formatted in a separate documentation view; the original source must not be reformatted solely to add comments.

Այս փաստաթուղթը հաստատում է ամբողջական ֆայլացանկն ու երկլեզու՝ ֆայլի մակարդակի նպատակը։ Տող առ տող բացատրությունը առանձին փուլային աշխատանք է․ այն պետք է կազմվի ֆայլի իրական բովանդակությունից, ոչ թե ենթադրվի անունից։ Յուրաքանչյուր աղբյուրային ֆայլի համար ուղեկից բաժինը պետք է կապի ֆիզիկական տողերի միջակայքերը վարքի հետ և հայերեն ու անգլերեն բացատրի ոչ ակնհայտ հրահանգները։ Մեծ minified ֆայլերը պետք է նախ ձևաչափվեն միայն փաստաթղթավորման տեսքում․ մեկնաբանություններ ավելացնելու համար սկզբնական կոդը չպետք է մեխանիկորեն վերաձևավորվի։