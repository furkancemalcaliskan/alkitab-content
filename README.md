# Al-Kitab Content

Downloadable resources for Al-Kitab: Quran & Tafsir.

This repository contains files from [QuranAppInventory](https://github.com/AlfaazPlus/QuranAppInventory).
Thanks to Faisal Khan and the AlfaazPlus contributors for creating and maintaining these resources.

See the [repository license](LICENSE).

## Content sources and licensing

Al-Kitab Content hosts files inherited from QuranAppInventory and the catalogs required to locate those resources. The `tafsirs/` directory contains an AlfaazPlus snapshot for private integration testing. The Android app currently retrieves tafsir from AlfaazPlus. Recitation audio and spoken translations are delivered from the providers listed in the catalogs.

### Hosted resources

| Paths | Source | Rights and attribution |
| --- | --- | --- |
| `atlas/`, `images/`, `templates/`, `wbw/`, `wbw_v2/`, `audio_timings/`, `wbw_timings/` | [AlfaazPlus/QuranAppInventory](https://github.com/AlfaazPlus/QuranAppInventory) | Upstream repository declares [GPL-3.0](https://github.com/AlfaazPlus/QuranAppInventory/blob/master/LICENSE). Credit Faisal Khan and the AlfaazPlus contributors. The upstream declaration records the repository license. Third-party data, source fonts, images, and timing editions require their own provenance and terms. |
| `qpc` Release | [QuranAppInventory QPC archives](https://github.com/AlfaazPlus/QuranAppInventory/releases/tag/qpc) | Original release archives. The separate font redistribution terms for these exact builds have not been verified. |
| `inventory/translations/`, `inventory/recitations/`, `inventory/wbw/`, `inventory/templates/` | [AlfaazPlus/QuranApp inventory](https://github.com/AlfaazPlus/QuranApp/tree/master/inventory) | Inherited catalogs and translation files. Keep the translator and publisher metadata. The license and source of each inherited translation edition need verification. |
| `tafsirs/` | [AlfaazPlus tafsir catalog](https://api.alfaazplus.com/quran/tafsirs) and its chapter-range endpoint | Keep the catalog metadata and verse references with the responses. Verify the source edition and its redistribution terms before public distribution. |

### Provider terms

- **QuranEnc** permits republication of its eligible translation editions with the text, internal notices, source, publisher, and edition version preserved. Published copies should follow source corrections and updates. [QuranEnc conditions](https://quranenc.com/en/home/api)
- **Tanzil** permits verbatim distribution of its Arabic Quran text under its published terms with project credit, a link, and its notice. Tanzil translations have separate terms. [Arabic text](https://tanzil.net/docs/text_license) · [Translations](https://tanzil.net/trans/)
- **Quran Foundation and QuranicAudio** permit eligible direct audio downloads for end-user offline listening under their terms. Their developer terms prohibit public redistribution of Foundation content and raw API data. [Developer terms](https://api-docs.quran.com/legal/developer-terms/) · [Audio hosts and offline use](https://api-docs.quran.foundation/docs/tutorials/faq/)
- **Tarteel QUL** directs users to the license of each resource. A matching tafsir title or an available export does not identify the digital edition used by AlfaazPlus. [QUL FAQ](https://qul.tarteel.ai/faq)
- **QuranDB** describes use of its text and audio in noncommercial applications. **EveryAyah** provides a download index. The reviewed pages do not establish a public mirror grant for the specific inherited files. [QuranDB](https://qurandb.com/) · [EveryAyah](https://everyayah.com/data/)
- **QUD** prohibits public mirrors of data governed by QUA Dataset License 1.0. The applicable source and version have not been verified for the inherited timing files. [QUA dataset license](https://github.com/QUD-Technologies/quranic-universal-audio/blob/main/LICENSE)
- **MP3Quran** permits copying its site material. The catalog uses the provider's own audio URLs. [MP3Quran terms](https://www.mp3quran.net/bn/privacy/)
