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
