# Hadith data sources and licensing review

This note records the publication checks for the Ummah Ecosystem Hadith section. It is not legal advice.

## Current publication status

The Hadith page is temporarily showing a licensing-review notice. The previous implementation fetched both `ben-*` Bengali editions and `ara-*` Arabic editions from the fawazahmed0 Hadith API and described both as covered by the Unlicense. That blanket statement was not sufficiently supported, so the live page no longer displays those records until the rights for each edition are confirmed.

## Sources reviewed

### HadeethEnc (Bengali)

Website: https://hadeethenc.com/bn/

Its published terms allow downloading and republishing its translations only if:
- the content is not modified, added to, or deleted from;
- HadeethEnc and the publisher are clearly credited;
- the version number and transcript information are retained;
- translations are kept up to date with the latest version;
- notes about translations are reported to the source; and
- inappropriate advertisements are not shown with the hadith content.

This is a curated hadith encyclopedia, not a complete Bengali translation of all six major collections. Use only records actually supplied by HadeethEnc and comply with all of its conditions.

### HadithBD

Website: https://www.hadithbd.com/

HadithBD states that ordinary reading, learning, and sharing individual hadith for dawah are permitted, but copying, scraping, or downloading whole books, chapters, or large amounts of its digital data for websites, apps, APIs, datasets, software, or public repositories requires its written permission. Therefore, do not use its Bengali translation dataset in this app without written permission.

### fawazahmed0/hadith-api

Repository: https://github.com/fawazahmed0/hadith-api

The project provides multiple language editions, but the existence of a repository-level open-source licence is not by itself proof that every included translation or digitized edition can be redistributed. Confirm the source and redistribution rights for each specific edition, especially Bengali, before enabling it. Do not label all Arabic and Bengali content as Unlicense without edition-level evidence.

### Sunnah.com API

Developer information: https://sunnah.com/developers

Sunnah.com says its API provides access to a portion of its data and requires an API key. Request access and review the applicable terms before integration or redistribution.

## Requirements before enabling the six-book reader

- Confirm the source and redistribution licence/permission for each Arabic edition.
- Confirm the translator, publisher, and reuse permission for each Bengali translation.
- Keep the original collection name, hadith number, edition/numbering note, and source attribution with every record.
- Do not scrape or bulk-copy content from a website whose terms prohibit it.
- If permission is limited to unchanged text or excludes ads/commercial use, implement those limits in the app.
- Keep a record of the source URL, edition/version, licence/permission, and date checked.

## Planned collections

1. Sahih al-Bukhari
2. Sahih Muslim
3. Sunan Abi Dawud
4. Jami' at-Tirmidhi
5. Sunan an-Nasa'i
6. Sunan Ibn Majah


## Review update (3 December 2026)

- The HadeethEnc Bengali site explicitly permits downloading and republishing its translations subject to the seven conditions listed above. The site also provides a content-download feature and identifies an API service for developers through IslamHouse. This makes it a suitable candidate for a later compliant integration, but the conditions must be implemented and the current version/API access details confirmed. It is a selected encyclopedia of translated Prophetic hadiths and explanations, not a complete Bengali edition of all six collections.
- The current website now links users to HadeethEnc Bengali for selected translated hadiths rather than copying its content into Ummah Ecosystem.
- The fawazahmed0 repository README documents API endpoints and repository licensing, while its editions metadata lists Bengali editions with author/source fields marked "Unknown" or blank. A repository-level Unlicense notice alone does not establish the provenance and redistribution rights of every included third-party text. Keep the six-book Bengali/Arabic dataset disabled until each edition's source and rights are confirmed.
- IslamHouse lists a dedicated Hadith Encyclopedia API for developers. Contact/request the official API documentation and access conditions before implementing an API integration.
- Sunnah.com also offers a developer API; access and applicable terms must be confirmed before use.

### Review references

- HadeethEnc Bengali terms and download information: https://hadeethenc.com/bn/
- IslamHouse developer services (includes Hadith Encyclopedia API): https://s.islamhouse.com/service/tech-services/ar
- fawazahmed0 API README: https://github.com/fawazahmed0/hadith-api
- fawazahmed0 editions metadata: https://github.com/fawazahmed0/hadith-api/blob/1/editions.json
- Sunnah.com developer information: https://sunnah.com/developers
