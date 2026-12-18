# SA Tools Quran API

A free Quran API by **SA Tools** ([satools.xyz](https://satools.xyz)), served straight from this repository through public CDNs. No API key, no sign-up — just GET the JSON.

- **114 surahs**, **6,236 verses**
- **493 editions** (translations and Arabic texts) in **98 languages**, including Latin/roman variants
- **3 Bengali translations** (Muhiuddin Khan, Zohurul Hoque, Abu Bakr Zakaria), each also in roman (`-la`) and roman-with-diacritics (`-lad`) form
- **Bengali pronunciation (uccharon)** edition `ben-uccharon` — the Arabic text written in Bengali script, ayah by ayah (e.g. বিছমিল্লাহির রাহমানির রাহিম।)
- Every endpoint is available as `.json` and minified `.min.json`

**Live demo:** [হাদিসের আলো](https://shuvo.taste-of-bangladesh.cv/) — a Bengali Hadith and Quran site powered by this API.

## Base URLs

Primary (jsDelivr):

```
https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/{endpoint}
```

Fallback mirrors — same paths, use them if the primary fails:

```
https://cdn.statically.io/gh/fbimposter33-hue/quran-api-by-shuvo/1/{endpoint}
https://raw.githubusercontent.com/fbimposter33-hue/quran-api-by-shuvo/1/{endpoint}
```

> Always include a fallback in your code: if one CDN is down or a file is too large for it, retry the same path on the next mirror, and try `.json` if `.min.json` fails (or the other way round).

## Endpoints

### List editions

All editions, with author, language and links:

- https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions.json
- https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions.min.json

Bengali editions only:

- https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions-bn.json
- https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions-bn.min.json

### List surahs

All 114 surahs with Bengali, Arabic and English names, revelation place (Makki/Madani) and verse counts:

- https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/surahs.json

### One edition (whole Quran)

```
https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/{edition}.json
```

Example — the whole Quran in Muhiuddin Khan's Bengali translation:

https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/ben-muhiuddinkhan.json

Add `-la` to an edition name for a Latin/roman script version, or `-lad` for roman script with diacritical marks, where available:

https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/ben-muhiuddinkhan-la.json

### One surah (chapter)

```
https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/{edition}/{chapterNo}.json
```

Example — Surah Al-Fatiha (chapter 1) in Bengali:

https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/ben-muhiuddinkhan/1.min.json

Example — Surah Al-Fatiha in Bengali pronunciation (uccharon):

https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/ben-uccharon/1.min.json

Example — Surah Al-Fatiha in Arabic (Uthmani Hafs):

https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/ara-quranuthmanihaf/1.min.json

### One verse

```
https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/{edition}/{chapterNo}/{verseNo}.json
```

Example — chapter 5, verse 10:

https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/ben-muhiuddinkhan/5/10.json

### Juz, ruku, page, manzil and maqra

```
https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/{edition}/juzs/{juzNo}.json
https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/{edition}/rukus/{rukuNo}.json
https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/{edition}/pages/{pageNo}.json
https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/{edition}/manzils/{manzilNo}.json
https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/{edition}/maqras/{maqraNo}.json
```

### Quran info

Details about the Quran's structure — chapters, verses, juzs, sajdas, rukus, pages, manzils and maqras:

- https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/info.json
- https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/info.min.json

### Arabic fonts

List of Arabic fonts for displaying the Quran text:

- https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/fonts.json
- https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/fonts.min.json

## বাংলা অনুবাদসমূহ

বাংলা অনুবাদ পাওয়া যায় ৩ জন অনুবাদকের:

| অনুবাদক | Edition | লিংক |
|---|---|---|
| মুহিউদ্দিন খান | `ben-muhiuddinkhan` | https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/ben-muhiuddinkhan.json |
| জহুরুল হক | `ben-zohurulhoque` | https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/ben-zohurulhoque.json |
| আবু বকর যাকারিয়া | `ben-abubakrzakaria` | https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/ben-abubakrzakaria.json |

আরবি আয়াতের **বাংলা উচ্চারণ** পাওয়া যায় `ben-uccharon` edition-এ, যেমন সূরা ফাতিহা: https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions/ben-uccharon/1.min.json

প্রতিটি অনুবাদের রোমান রূপও আছে: edition-এর শেষে `-la` (রোমান) বা `-lad` (ডায়াক্রিটিকসহ রোমান) যোগ করুন, যেমন `ben-muhiuddinkhan-la`।

শুধু বাংলা সংস্করণের তালিকা পেতে: https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/editions-bn.min.json

সূরার তালিকা (বাংলা, আরবি ও ইংরেজি নাম, মক্কি/মাদানি, আয়াত সংখ্যা): https://cdn.jsdelivr.net/gh/fbimposter33-hue/quran-api-by-shuvo@1/surahs.json

## Credit and licence

This repository is a fork of [fawazahmed0/quran-api](https://github.com/fawazahmed0/quran-api) by Fawaz Ahmed, who collected and structured the data. All credit for the original work goes to him. The data is released under [The Unlicense](LICENSE), so it is free to use.

The Bengali pronunciation edition (`ben-uccharon`) uses the `pronunciation_bn` data from the [al_quran](https://github.com/Khalidhassan3011/al_quran) package by Khalid Hassan, MIT licence (Copyright (c) 2022 Khalid Hassan). Two ayahs empty in that dataset (26:1 and 26:227) were filled from the same uccharon text as published by muslimbangla.com and quranbn.com.

Maintained for SA Tools by Shuvo Ahmed — [satools.xyz](https://satools.xyz) · Live site: [হাদিসের আলো](https://shuvo.taste-of-bangladesh.cv/)
