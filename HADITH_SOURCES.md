# Hadith data sources and licensing review

This document tracks source, edition, and reuse checks for the Ummah Ecosystem Hadith section. It is not legal advice.

## Current publication status

The Hadith section currently displays the names of the six planned collections only. It does not publish copied hadith records, translations, grades, or commentary. This is intentional: no bulk dataset will be enabled until the source and redistribution permission for each edition and translation are confirmed.

## Sources reviewed

### HadithBD

Website: https://www.hadithbd.com/

HadithBD states that copying, scraping, or downloading whole books, chapters, or large amounts of its digital data for websites, apps, APIs, datasets, software, public repositories, or print requires written permission. Do not use its digital dataset in this project unless written permission is obtained.

### Sunnah.com

Website: https://sunnah.com/

Sunnah.com states that scraping and mass reproduction of entire books or collections on other websites are not permitted. Its terms allow reproducing individual hadith or selected excerpts for teaching and presentation purposes. Sunnah.com provides an API for a portion of its data; an API key is required. Request the key and obtain the applicable written terms before integrating, caching, or republishing API records. Do not use scraping or bulk-copying as a substitute for API permission.

### Digitized Arabic editions and open-data repositories

A repository's software licence does not automatically prove that every included digitized book, Arabic text edition, database, or translation can be redistributed. For each proposed collection edition, identify the underlying printed edition or publisher, check the rights attached to the digitized text and database, and retain evidence of permission or a clearly applicable open licence. Do not make a blanket licence claim for all records in a repository.

### Open Hadith Data (Jaguar16/open-hadith-data) — candidate, not approved for publication

Repository: https://github.com/Jaguar16/open-hadith-data

The repository's README describes six major collections among its dataset, says the dataset is extracted from sunnah.com, and labels its structured data CC0. Its DATA_LICENSE.md separately claims the original Arabic hadith texts are public domain, while warning that the English translations come from sunnah.com and may have separate rights. The repository also explicitly disclaims guarantees of completeness or correctness.

Important limitation: the CC0 statement covers the dataset's structured data/organization, and the repository's own assertion about Arabic texts is not independent proof that its mass extraction and redistribution comply with sunnah.com's terms or that every record is accurate. Because the source identifies sunnah.com as the extraction origin, do not import or publish this dataset until the applicable upstream terms are checked and, where needed, written permission is obtained. Do not use its English translations. Arabic-only use remains on hold pending this review.

### CTAN `hadith` package — promising candidate, not yet approved for publication

Package page: https://www.ctan.org/tex-archive/macros/unicodetex/latex/hadith

The CTAN package page describes Arabic text for all six planned collections and states that its distributed Hadith text data files (`.def`) are public domain, attributing the data source to `fawazahmed0/hadith-api` and The Unlicense. It also lists collection counts and chapters. This is a stronger, more specific rights statement for the package's own distributed text files than a repository software licence alone.

#### Preliminary inspection (3 December 2026)

- The CTAN package directory exposes separate text-data folders for all six planned books, plus Muwatta Malik.
- The visible directory listings contain 98 Bukhari chapter files, 57 Muslim, 43 Abu Dawud, 49 Tirmidhi, 52 Nasa'i, and 38 Ibn Majah. These are directory/file counts, not independently verified hadith totals.
- The Bukhari folder's chapter 1 file contains hadith numbers 1–7. Bukhari number 1 begins with the Arabic wording “إنما الأعمال بالنيات”. This is only a preliminary spot-check; it does not establish accuracy of all records or any of the other five collections.
- The Bukhari number 1 record includes Arabic text and an English translation in the same generated record. Any future Arabic-only extraction must deliberately exclude the English translation and must not accidentally publish it.
- The apparent total-count difference is explained by scope: the CTAN catalogue/README describes 36,390 hadiths across seven collections, including Muwatta Malik, while the package PDF lists 34,532 across the six books planned for this project. Treat these as package-reported totals, not independently audited counts.
- The package page identifies version 1.1.0. Its documentation labels the `.def` text data files public domain and the classical source texts public domain, while identifying `fawazahmed0/hadith-api` as the source. This is a useful explicit declaration from the package distributor, but the underlying source chain and any upstream terms still need careful review before bulk republication.

Remaining checks before use:
- Inspect the actual downloaded package and confirm the Arabic data files are included and covered by the stated public-domain designation.
- Compare samples from each of the six books against reliable printed/recognized Arabic editions, including original numbering and chapter references.
- Check for missing, duplicate, or malformed records; do not assume package-reported totals prove completeness.
- Exclude English translations and grade labels unless their separate sources and rights are independently established.
- Preserve the required source credit and note the exact CTAN package version/revision.
- Do not publish any records until the upstream redistribution question and all accuracy checks are resolved.

The upstream `fawazahmed0/hadith-api` repository has an Unlicense file, but its `editions.json` often lists Arabic edition authors as “Unknown” and leaves source fields blank; its References.md lists multiple websites, including sources with different reuse conditions. Therefore, do not treat the upstream repository's code/data licence as blanket proof for every included text. The CTAN package's own stated status is a candidate for further verification, not blanket approval of all upstream editions.

## Requirements before enabling the six-book reader

- Verify the Arabic text source and redistribution rights for each collection and edition.
- Verify the Bengali translator, publisher, edition, and permission for each translation.
- Preserve the original collection name, book/chapter reference, hadith number, edition/numbering note, and source attribution.
- Do not invent hadith text, numbers, narrator details, grades, or commentary.
- Do not scrape or bulk-copy content where the source terms prohibit it.
- Keep a record of the source URL, edition/version, licence or written permission, and date checked.
- If permission has limits (for example, attribution, no modification, or no commercial use), implement those limits in the website.

## Planned collections

1. Sahih al-Bukhari
2. Sahih Muslim
3. Sunan Abi Dawud
4. Jami' at-Tirmidhi
5. Sunan an-Nasa'i
6. Sunan Ibn Majah

## Review update (3 December 2026)

- HadithBD's current notice requires written permission for large-scale digital reuse.
- Sunnah.com's current reproduction policy does not permit scraping or mass reproduction of complete collections. Its developer page describes API access by key; obtain and review the applicable terms before integration.
- No Bengali translation edition has yet been approved for bulk publication in this project.
- The six-book page therefore remains a collection selector/placeholder until edition-level rights and accurate data are verified.

## References

- HadithBD reuse notice: https://www.hadithbd.com/
- Sunnah.com reproduction and source notes: https://sunnah.com/about
- Sunnah.com developer information: https://sunnah.com/developers
- CTAN hadith package: https://www.ctan.org/tex-archive/macros/unicodetex/latex/hadith
- CTAN package documentation: https://ctan.katoptra.org/macros/unicodetex/latex/hadith/doc/hadith-doc.pdf
- CTAN package data directory: https://ctan.katoptra.org/macros/unicodetex/latex/hadith/tex/
- Bangladesh Copyright Office: https://copyrightoffice.gov.bd/


## Additional upstream provenance review (3 December 2026)

A review of public issues in the cited upstream repository found that the provenance question remains unresolved:

- Issue #129 asks for the source and licence of the Arabic texts. The only reply points to the repository's Unlicense file; it does not identify the original printed/digital edition or provide a separate permission statement for the source text.
- Issue #138 specifically asks which edition/source was used for `ara-bukhari`, whether redistribution permission was obtained, and whether the Unlicense covers the text itself or only the repository contribution/compilation. The issue remains open with no maintainer answer visible at the time of review.
- Issue #128 also asks which Arabic edition was used and who translated certain other-language editions; it remains open. This reinforces that edition-level provenance is not consistently documented.
- Issue #140 concerns a formatting defect in an English Muslim record; it is not evidence about Arabic text accuracy, but it shows that records can contain data-quality defects.

These issue discussions do not prove that redistribution is prohibited. They do mean that the upstream source edition and rights chain are not sufficiently documented for this project's standard. CTAN's Public Domain declaration is useful evidence about the package distributor's stated status for its `.def` files, but the upstream provenance questions remain unresolved. Keep all six collections on hold; do not bulk import or publish until the actual archive contents, source edition, and redistribution basis are established. Do not use English translations or grades.


## Alternative-source review (3 December 2026)

A search for alternative reusable Arabic data did not identify an independent six-book corpus with sufficiently documented edition-level provenance and redistribution rights.

- The API documentation at sahih-al-bukhari.com describes a curated dataset based largely on the same fawazahmed0/hadith-api source. It explicitly excludes records where licensing/source is unclear (419 records across the six collections in the version described) and distinguishes usable Arabic from English translations. This is useful evidence that individual records need filtering, but its documentation does not itself grant Ummah Ecosystem permission to republish its API output. Do not copy its records or API data without reviewing its own terms and source permissions.
- i-muslim's downloads page also attributes Arabic editions to the same upstream hadith-api and labels the Arabic public domain, while distinguishing third-party translations as proprietary. It does not independently identify the printed/digital source edition for each collection; therefore it does not resolve the provenance gap.
- Other discovered datasets either reuse the same upstream sources, have unclear or non-commercial-only terms, or do not provide adequate per-edition source details. Do not assume that a dataset described as “open” or “public domain” has cleared the rights of all included source texts.

Decision: no alternative source is approved for bulk import at this time. Continue to keep the six-book reader as a placeholder. A future candidate must provide (1) the exact source edition for each collection, (2) a clear redistribution grant or public-domain basis covering the actual digitized text, (3) numbering and chapter metadata that can be checked against recognized editions, and (4) a way to exclude any separately copyrighted translations and annotations.


### New candidate: samt-qa/open-hadith-data — strong verification methodology, not approved for publication

Repository: https://github.com/samt-qa/open-hadith-data

Reviewed on 3 December 2026:
- The README describes 27 collections and says each book is extracted from a base edition, collated character-by-character against a second independent edition, with a third witness from fawazahmed0/hadith-api for the six canonical books. Differences are queued for review rather than automatically corrected.
- The README reports 7,481 Bukhari, 7,733 Muslim, 5,274 Abu Dawud, 4,344 Tirmidhi, 5,765 Nasa'i, and 4,341 Ibn Majah records. These are the project's own counts, not independently audited totals.
- The repository separates hadith text from modern editor notes and grades. Its generated data/documentation/decisions are declared CC BY 4.0; code is MIT. The licence file explicitly says classical hadith matn/isnad are public domain, while modern editors' footnotes, grades, vocalisation and numbering remain with their rights holders.
- The provenance file identifies the base sources for the six collections as fawazahmed0 Arabic JSON editions under The Unlicense, and identifies comparison witnesses from al-Maktaba al-Shamela via Turath. However, the underlying Shamela/Turath editions are marked with unresolved publication rights and are not redistributed. The repository's source notes also record text gaps, numbering issues, and known defects in some witnesses.
- The project is valuable because it documents edition provenance, comparison, corrections, and data-quality caveats much more carefully than a typical JSON dump. But its six-book comparison still relies in part on the same fawazahmed0 source whose original edition/rightsholder questions remain unresolved in this review. Its own CC BY 4.0 data licence does not grant rights to third-party source texts or modern editorial material.

Decision: keep this as a research and verification lead only. Do not import or publish its six-book records until the rights status of each underlying base edition is independently established, and confirm that the exact exported files contain only the public-domain text fields (not protected notes, grades, vocalisation, or numbering). Do not display its modern grades or editorial notes. Do not assume its cross-checking method alone proves every hadith text is correct.

References:
- Repository README: https://github.com/samt-qa/open-hadith-data
- Provenance ledger: https://github.com/samt-qa/open-hadith-data/blob/main/PROVENANCE.md
- Data licence: https://github.com/samt-qa/open-hadith-data/blob/main/LICENSE-DATA.md


### New candidate: A-Kamran/SemanticHadith-V2 — CC0 declared, source-text rights not independently cleared

Repository: https://github.com/A-Kamran/SemanticHadith-V2

Reviewed on 3 December 2026:
- The repository contains a Semantic Hadith knowledge graph and ontology, with Arabic hadith text, narrator chains, and linked metadata. Its GitHub repository metadata identifies CC0 1.0, and the repository includes a CC0 legal text.
- The project's MIRO documentation identifies `http://www.islamicurdubooks.com/` as the source knowledge location. It does not identify the exact printed/digital edition for each of the six collections, nor provide a collection-by-collection rights statement or a permission record from that source website.
- CC0 is a declaration by the repository affirmer to the extent of rights that person owns. The CC0 text itself disclaims responsibility for clearing rights belonging to other people. Therefore, the repository's CC0 declaration is not independent proof that third-party transcribed source texts or database material were theirs to dedicate.
- The ontology documentation is useful for understanding the data model and narrator-chain structure, but that does not establish hadith text accuracy, completeness, or canonical numbering. The research paper citation in the README is not a substitute for a documented source edition and reuse permission.
- A separate downstream project, arriqaaq/ilm, reports 34,457 records across the six collections and labels the source “Academic open access”; that is a downstream project's description, not a license grant from the original source website or proof of edition-level rights. Do not rely on that label as clearance.

Decision: research lead only; not approved for Ummah Ecosystem publication or bulk import. Before reconsidering, obtain written clarification from the SemanticHadith authors and, if applicable, the source website/rightsholder covering redistribution of the exact Arabic text and database. Then independently verify collection coverage, printed edition, hadith numbering, and sample text accuracy. Exclude English translations and any separately protected annotations. Keep the six-book reader as a placeholder meanwhile.

References:
- Repository: https://github.com/A-Kamran/SemanticHadith-V2
- README: https://github.com/A-Kamran/SemanticHadith-V2/blob/main/README.md
- MIRO provenance documentation: https://github.com/A-Kamran/SemanticHadith-V2/blob/main/MIRO.md
- CC0 text: https://github.com/A-Kamran/SemanticHadith-V2/blob/main/LICENSE


### New candidate: ibnmukthar/thehadithproject — Bukhari dossier; licence scope and upstream rights unresolved

Repository: https://github.com/ibnmukthar/thehadithproject

Reviewed on 3 December 2026:
- The repository README describes a public hadith research project and says its collection files live under `data/collections/<id>/`. The Bukhari collection README documents 7,589 source-reference records, a standard-number crosswalk, and machine-proposed isnad/matn parsing. It explicitly says machine-generated chains and splits are proposals, not verified readings.
- The Bukhari source dossier identifies two upstream sources: Open-Hadith-Data CSV files under ODbL 1.0 (database) + DbCL 1.0 (contents), and fawazahmed0/hadith-api under the Unlicense for the repository, with a public-domain claim for Arabic text typeset on sunnah.com. The dossier says its own text spine is taken from Open-Hadith-Data where aligned, while fawazahmed0 supplies numbering/book-boundary crosswalk and text of last resort.
- The project root's LICENSE-DATA.md declares CC BY 4.0 for everything under `src/data/`, generated files under `public/api/`, and research memos under `docs/research/`. However, the collection README places the Bukhari collection under root-level `data/collections/`, which is not among those listed licensed paths. Therefore the repository's CC BY 4.0 statement does not clearly cover the Bukhari collection files themselves.
- The underlying Open-Hadith-Data and fawazahmed0 rights/provenance questions are already unresolved in this audit. The project's careful alignment and numbering notes are useful research documentation, but they do not independently establish upstream redistribution rights or guarantee every text is correct.
- The Bukhari README documents that its numbering follows the Muhammad Fu'ad Abd al-Baqi numbering used on sunnah.com, including sub-number conventions, and explains that the Open-Hadith-Data row numbers are not the standard numbering. This is useful for auditability but still depends on the cited upstream witnesses.
- The repository's stated CC BY 4.0 licence is not a reason to assume every file in the repository is covered; exact path scope and upstream obligations must be respected.

Decision: research lead only; not approved for import or public display. Do not use the Bukhari files unless the project maintainer clarifies in writing whether root-level `data/collections/` is intentionally licensed and identifies the rights basis for the upstream Open-Hadith-Data and fawazahmed0 Arabic text. Any future review must also inspect the exact frozen files, exclude modern protected annotations, and independently check numbering and text against identified printed editions. This candidate currently documents Bukhari, not a cleared six-collection release.

References:
- Repository README: https://github.com/ibnmukthar/thehadithproject
- Data licence: https://raw.githubusercontent.com/ibnmukthar/thehadithproject/main/LICENSE-DATA.md
- Bukhari source and numbering dossier: https://raw.githubusercontent.com/ibnmukthar/thehadithproject/main/data/collections/bukhari/README.md


### New candidate: sahih-al-bukhari.com Hadith API — useful record-level filtering, not approved for Ummah Ecosystem

API documentation: https://sahih-al-bukhari.com/api/
Source notes: https://sahih-al-bukhari.com/about/

Reviewed on 3 December 2026:
- The API documentation says it serves Arabic records for all six target collections and gives a per-record source and licence field. It says English is always null in the API, which fits this project's Arabic-only initial-release constraint.
- The documentation says Arabic records are served only when identical to the `fawazahmed0/hadith-api` dataset, which it describes as released under The Unlicense/public-domain dedication. It says each record was checked against that dataset on 9 November 2026.
- It explicitly excludes records sourced from an OpenITI edition under CC BY-NC-SA 4.0, records from AhmedBaset/hadith-json where no data licence is stated, and some Sunan records whose source could not be confirmed. The API documentation reports 33,971 served records and 419 excluded for licence/source reasons across the six books in the described build. These are the API publisher's reported figures, not independently audited counts.
- The API asks users to cite the collection and number, link the API publisher's canonical hadith page, and credit fawazahmed0 for the Arabic. It states that its own numbering, book/chapter structure, grades, topic tags, confirmation counts, search index and permalinks are copyrighted by the API publisher. Do not copy those metadata fields into Ummah Ecosystem without a separate permission or licence covering them.
- The API's About page confirms that the Arabic in the served Bukhari and most served Muslim records comes from fawazahmed0; it also explains that Muslim uses reader numbering and is not necessarily the standard numbering used elsewhere. It reports other sources for some records on the reading website, but the API documentation says those records are excluded from API output.
- This is more transparent than a raw bulk JSON dump because it provides record-level source/licence information and excludes some records with unclear rights. However, it relies on the same fawazahmed0 upstream source whose exact original edition and rights chain remain unresolved in this audit. The API publisher's own declaration does not independently establish that the upstream source had authority to dedicate every digitized text to the public domain.
- The API documentation describes free access and rate limits, but it is not a clear, complete licence grant to mirror/cache/re-publish the API's full dataset in a separate website or app. Its attribution request and copyright notice for metadata must be respected; obtain written clarification before bulk integration or mirroring.

Decision: do not bulk download, mirror, or publish this API's records in Ummah Ecosystem yet. It may be considered for a small, record-by-record reference integration only after confirming the current API terms, whether caching/display in a separate public website is allowed, and the rights chain for the exact Arabic source. If reconsidered, use only records whose response explicitly marks the Arabic as permitted, exclude all English and publisher-owned metadata unless separately licensed, preserve the requested attribution/canonical link, and independently verify Arabic text and numbering against recognized editions. Keep the six-book reader as a placeholder for now.

References:
- API documentation and record-level licence/attribution rules: https://sahih-al-bukhari.com/api/
- Publisher's source notes: https://sahih-al-bukhari.com/about/
- Upstream provenance questions already tracked above: https://github.com/fawazahmed0/hadith-api/issues/129 and https://github.com/fawazahmed0/hadith-api/issues/138


### New candidate: i-muslim Arabic Hadith downloads — explicit public-domain claim, upstream edition still unresolved

Downloads and licence model: https://i-muslim.com/ur/downloads

Reviewed on 3 December 2026:
- The downloads page provides Arabic JSON endpoints for all six planned collections without an API key. It labels the Arabic classical editions as public domain and says the Arabic is returned verbatim.
- Its published Arabic record counts are: Bukhari 7,580; Muslim 7,360; Abu Dawud 5,272; Tirmidhi 3,924; Nasa'i 5,679; Ibn Majah 4,338. These are i-muslim's live published counts, not independently audited totals.
- The page makes clear that there is no single licence for the whole dataset: each item is governed by its original author's licence. It separates i-muslim-authored CC0 translations from third-party translations; when a third-party translation's redistribution licence is unclear, it returns metadata only and leaves the text null. This is a useful rights-aware design. This project does not need any English or other non-Arabic translation.
- The Arabic source links point to jsDelivr copies of `fawazahmed0/hadith-api`, specifically its `ara-*` editions. This is the same upstream source already reviewed above. The i-muslim page's public-domain label is a clear assertion by the distributor, but it does not identify the exact printed edition/rightsholder or independently establish that the upstream contributor had authority to dedicate every digitized edition to the public domain.
- The download page documents public access to its JSON endpoint, but its licence model describes the source texts as public-domain originals rather than giving a separate blanket licence for i-muslim's API metadata or service. If using the API rather than the underlying public-domain text, confirm whether mirroring, caching, and republication are allowed; do not copy i-muslim's metadata or editorial additions without permission.
- No Bengali translation rights are established by this source. Do not import grades, non-Arabic translations, or other protected editorial metadata.

Decision: promising lead, but not approved for bulk import/publication yet. The public-domain claim is explicit and the six Arabic endpoints are available, but the underlying edition/provenance concern is the same unresolved fawazahmed0 chain already documented above. Before use, request written confirmation from i-muslim identifying the source edition/rightsholder for each of the six Arabic collections and confirming the right to redistribute the exact Arabic text in a separate website/app. Independently compare samples and numbering against recognized editions. If those checks are satisfactory, use only Arabic text and the minimum factual citation fields; keep all other translations and metadata excluded.

References:
- Downloads page and six Arabic endpoints: https://i-muslim.com/ur/downloads
- Licence model (linked from the same page): https://i-muslim.com/ur/downloads
- Example upstream Arabic source linked for Bukhari: https://cdn.jsdelivr.net/gh/fawazahmed0/hadith-api@1/editions/ara-bukhari.min.json
- Existing upstream provenance issues: https://github.com/fawazahmed0/hadith-api/issues/129 and https://github.com/fawazahmed0/hadith-api/issues/138


### New candidate: Open-Hadith-Data / Islam Ware files — explicit database licences, but upstream file-rights chain is unclear

Repositories:
- Open-Hadith-Data: https://github.com/mhashim6/Open-Hadith-Data
- Original-file mirror: https://github.com/ceefour/hadith-islamware

Reviewed on 3 December 2026:
- Open-Hadith-Data README says it contains all six planned collections, plus Muwatta Malik, Musnad Ahmad, and Sunan al-Darimi. It provides Arabic with diacritics and a separate unvocalized text file; its README also describes an elaboration/commentary column. This project must exclude elaboration/commentary unless separately cleared.
- Open-Hadith-Data's LICENSE explicitly applies the Open Database License (ODbL 1.0) to the database and the Database Contents License (DbCL 1.0) to rights in individual database contents. These are real, identifiable licences, not just a repository's software licence. ODbL has attribution/share-alike obligations for adapted databases; the exact obligations must be followed if this dataset is ever used.
- However, its README points to the original ceefour/hadith-islamware repository as the source of the CSV files. That repository's README says the files are a Hadith database from Islam Ware, gives “Copyright (C) 2006-2014 Islam Ware,” and says they were provided for preservation purposes. The mirror repository has an Unlicense text, but the README does not establish that the person who uploaded it owned Islam Ware's rights or was authorized to dedicate the underlying database/text to the public domain.
- The upstream Islam Ware downloads URL is listed as the original source, but no clear, independently verifiable grant from Islam Ware for redistribution of these exact six digital editions was found in this review.
- The ODbL/DbCL licence from the later Open-Hadith-Data project is a meaningful licence statement for the database compilation and contents to the extent its publisher had rights to grant them. It cannot by itself resolve possible third-party rights retained by Islam Ware or prove the uploader had authority to relicense the source files.
- The README describes the files as containing hadith plus elaboration. Do not import the elaboration column, editorial material, or unverified numbering. The repository's statement that it includes the six books does not independently verify accuracy, completeness, or standard hadith numbering.

Decision: not approved for publication yet. This is a genuinely different data lineage from fawazahmed0 and is worth following up, but the chain from Islam Ware to the preservation mirror to Open-Hadith-Data needs written clarification. Ask Islam Ware (or the verified rights holder) to confirm that the exact six Arabic digital collections may be redistributed, and ask the Open-Hadith-Data maintainer to confirm the scope of its ODbL/DbCL grant and any upstream permission. If rights are confirmed, use Arabic text only, exclude elaboration and all translations, follow ODbL/DbCL attribution/share-alike terms, and independently validate sample texts and numbering before import.

References:
- Open-Hadith-Data README: https://github.com/mhashim6/Open-Hadith-Data
- Open-Hadith-Data ODbL/DbCL licence: https://github.com/mhashim6/Open-Hadith-Data/blob/master/LICENSE
- Islam Ware mirror README and copyright attribution: https://github.com/ceefour/hadith-islamware
- Islam Ware mirror licence file: https://github.com/ceefour/hadith-islamware/blob/master/LICENSE
- Independent source/rights caution and Wikisource note: https://everyapp.pro/hadith

### Alternative: Arabic Wikisource — CC BY-SA 4.0 for contributed text, but incomplete/edition-specific

Source example and licence description: https://www.halalcalculator.com/hadith/

Reviewed on 3 December 2026:
- HalalCalculator states that its Arabic chapters are loaded from Arabic Wikisource and identifies the Wikisource contributors' material as CC BY-SA 4.0. It says the source text is displayed as supplied, with the chapter links preserving that source edition.
- This is a distinct licensing route from the fawazahmed0 JSON family. For material actually contributed to Wikisource under CC BY-SA 4.0, reuse is possible if attribution and ShareAlike conditions are followed. Adapted material must retain the applicable licence; do not mix it into a proprietary-only dataset without checking compatibility.
- The same page warns that the Wikisource edition has not been independently checked by the site, its chapter index may be incomplete, and numbering differs between editions. It does not claim collection-wide completeness or scholarly certification.
- This route therefore may be suitable for carefully attributed, individually checked Arabic excerpts or chapters where the exact Wikisource page and edition are recorded. It is not yet a safe source for bulk-populating all six collections or claiming canonical numbering.

Decision: conditional candidate for limited, source-linked Arabic material only; not approved for a complete six-book import. Before use, inspect each target collection's actual Arabic Wikisource coverage, identify the exact edition/page and contributor licence, preserve attribution and CC BY-SA notices, and verify every displayed hadith number against the same edition. Do not use any HadeethEnc material or translation.

References:
- HalalCalculator source/edition and licence notes: https://www.halalcalculator.com/hadith/
- Arabic Wikisource: https://ar.wikisource.org/
- Creative Commons Attribution-ShareAlike 4.0: https://creativecommons.org/licenses/by-sa/4.0/


## Website integration update (3 December 2026)

A limited source-linked reader has been added to `service.html` for the first two Arabic Wikisource chapters covering Sahih al-Bukhari hadith numbers 1–10:
- Book of the Beginning of Revelation (numbers 1–7): https://ar.wikisource.org/wiki/صحيح_البخاري/كتاب_بدء_الوحي
- Book of Belief (numbers 8–10): https://ar.wikisource.org/wiki/صحيح_البخاري/كتاب_الإيمان

Implementation decision:
- The website links to the original Wikisource pages; it does not copy or host the Arabic hadith text in this pilot.
- Attribution is shown to Wikisource contributors, with a link to CC BY-SA 4.0 and to the source/edition disclosure at https://www.halalcalculator.com/hadith/.
- HalalCalculator's disclosure says the Arabic chapters are loaded from Wikisource and identifies contributor text as CC BY-SA 4.0, but also warns that its edition has not been independently checked, chapter indexing may be incomplete, and numbering differs by edition.
- Therefore this is a source-linked reading convenience, not approval of a complete dataset, not independent verification of the hadith text, and not a claim of scholarly certification.
- No Arabic text was copied into Ummah Ecosystem, no Bengali or English translation was added, and no HadeethEnc or fawazahmed0 data was used.
- The other five collections remain placeholders while independent source and licence checks continue.

This source-linking approach avoids republishing the underlying text in this pilot; it does not eliminate all legal questions about branding, link presentation, or later copying. Before any text is mirrored or bulk-imported, check the exact Wikisource page's licence/history and preserve the applicable attribution and ShareAlike requirements.
