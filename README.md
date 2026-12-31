---
license: other
license_name: public-domain-and-cc-by-4.0
license_link: LICENSE.md
language:
- sa
- en
- hi
pretty_name: Bhagavad Gita, all 700 verses (Sanskrit, IAST, Besant 1922, plain English, Hindi)
size_categories:
- n<1K
task_categories:
- translation
- text-retrieval
- question-answering
tags:
- bhagavad-gita
- gita
- sanskrit
- hinduism
- philosophy
- parallel-corpus
configs:
- config_name: verses
  data_files: data/verses.jsonl
  default: true
- config_name: words
  data_files: data/words.csv
- config_name: chapters
  data_files: data/chapters.csv
---

# Bhagavad Gita: all 700 verses as open data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25177259.svg)](https://doi.org/10.5281/zenodo.25177259)

Every verse of the Bhagavad Gita in Sanskrit (Devanagari), IAST transliteration, Annie Besant's 1922 English
translation, a plain-English meaning, a modern meaning in simple Hindi (based on Besant and checked verse by verse
against the original Sanskrit), a one-line summary in both languages and a word-by-word
gloss (9,008 words). Clean JSON, JSON Lines and CSV, ready for apps, search, study tools and language work.

This is the text behind **[readgita.com](https://readgita.com)**, where every verse has its own page with commentary, recordings
and a reading mode. If you build something with this data, please link to the verse pages (each record has its
`url`).

## Files

| File | What it holds |
|---|---|
| `data/verses.json` | all 700 verses, one object each (below) |
| `data/verses.jsonl` | the same, one verse per line |
| `data/verses.csv` | the same without the word list; half-lines joined with ` \| ` |
| `data/words.csv` | the word-by-word glosses: verse `id`, `position`, Sanskrit, IAST, English, Hindi |
| `data/chapters.json`, `.csv` | the 18 chapters: names in Sanskrit, IAST, roman and English, Hindi, verse count, summary |

## One verse

```json
{
  "id": "2.47",
  "chapter": 2,
  "verse": 47,
  "speaker": "Krishna",
  "sanskrit": [
    "कर्मण्येवाधिकारस्ते मा फलेषु कदाचन",
    "मा कर्मफलहेतुर्भूर्मा ते सङ्गोऽस्त्वकर्मणि"
  ],
  "iast": [
    "karmaṇyevādhikāraste mā phaleṣu kadācana",
    "mā karmaphalaheturbhūrmā te saṅgo’stvakarmaṇi"
  ],
  "translation_besant_1922": "Thy business is with the action only, never with its fruits; so let not the fruit of action be thy motive, nor be thou to inaction attached.",
  "meaning_english": "Your task is to act. You have no claim on the reward. Do the work without making the reward your motive, and resist the temptation to do nothing.",
  "meaning_hindi": "तुम्हारा अधिकार केवल कर्म करने में है, उसके फल में कभी नहीं। तुम फल को कर्म का कारण मत बनाओ, और कर्म न करने में भी तुम्हारा मोह न हो।",
  "summary_english": "Do your part fully; let go of the result.",
  "summary_hindi": "अपना काम पूरे मन से करो; फल की चिंता छोड़ दो।",
  "words": [
    {
      "sanskrit": "कर्मणि",
      "iast": "karmaṇi",
      "english": "in action, in what you do",
      "hindi": "कर्म में, जो तुम करते हो"
    },
    {
      "sanskrit": "एव",
      "iast": "eva",
      "english": "only",
      "hindi": "केवल"
    },
    "…"
  ],
  "url": "https://readgita.com/chapter-2/verse-47",
  "url_hindi": "https://readgita.com/hi/chapter-2/verse-47"
}
```

| Field | Meaning |
|---|---|
| `id` | `"chapter.verse"`, e.g. `"2.47"`; 700 verses, the usual (Gita Press) numbering |
| `besant_number` | chapter 13 only: Besant counts Arjuna's opening question as 13.1, so his numbers run one ahead |
| `speaker` | Krishna, Arjuna, Sanjaya or Dhritarashtra (Duryodhana in 1.3–11, quoted by Sanjaya) |
| `speaker_note` | when the speaker needs a word of explanation |
| `sanskrit`, `iast` | the verse's half-lines in Devanagari and in IAST, letter for letter (words joined as written) |
| `translation_besant_1922` | Annie Besant, *The Bhagavad-Gita*, 4th edition, 1922 |
| `meaning_english` | the verse's meaning in plain modern English, based on Besant's 1922 translation |
| `meaning_hindi` | a modern meaning in simple Hindi, based on Besant's 1922 English and checked verse by verse against the original Sanskrit |
| `summary_english`, `summary_hindi` | the verse in one line |
| `words` | each word: `sanskrit`, `iast`, `english` and `hindi` gloss |
| `url`, `url_hindi` | the verse's page on readgita.com, in English and in Hindi |

## Chapters

| # | Name | In English | Verses |
|---|---|---|---|
| 1 | Arjuna Vishada Yoga | The Yoga of Arjuna's Despair | 47 |
| 2 | Sankhya Yoga | The Yoga of Knowledge | 72 |
| 3 | Karma Yoga | The Yoga of Action | 43 |
| 4 | Jnana Karma Sannyasa Yoga | The Yoga of Knowledge and Action | 42 |
| 5 | Karma Sannyasa Yoga | The Yoga of Letting Go | 29 |
| 6 | Dhyana Yoga | The Yoga of Meditation | 47 |
| 7 | Jnana Vijnana Yoga | The Yoga of Knowledge and Wisdom | 30 |
| 8 | Akshara Brahma Yoga | The Yoga of the Imperishable | 28 |
| 9 | Raja Vidya Raja Guhya Yoga | The Yoga of the Royal Secret | 34 |
| 10 | Vibhuti Yoga | The Yoga of Divine Glories | 42 |
| 11 | Vishvarupa Darshana Yoga | The Yoga of the Cosmic Form | 55 |
| 12 | Bhakti Yoga | The Yoga of Devotion | 20 |
| 13 | Kshetra Kshetrajna Vibhaga Yoga | The Yoga of the Field and its Knower | 34 |
| 14 | Gunatraya Vibhaga Yoga | The Yoga of the Three Gunas | 27 |
| 15 | Purushottama Yoga | The Yoga of the Supreme Self | 20 |
| 16 | Daivasura Sampad Vibhaga Yoga | The Yoga of Two Kinds of Nature | 24 |
| 17 | Shraddhatraya Vibhaga Yoga | The Yoga of Three Kinds of Faith | 28 |
| 18 | Moksha Sannyasa Yoga | The Yoga of Freedom | 78 |

## Sources

- **Sanskrit and Besant's English:** Annie Besant, *The Bhagavad-Gita*, 4th edition (1922), as transcribed on
  Wikisource, with its printing errors corrected. Besant's own spelling is kept (Kuntî, Pându). Public domain.
- **IAST:** made letter for letter from the Devanagari.
- **Meanings, summaries and word glosses:** written for readgita.com from Besant's translation. In version 1.1.0 the
  Hindi meanings were checked verse by verse against the Sanskrit. Where the Sanskrit can be read in more than one way,
  both meanings keep Besant's reading, except in 2.5 and 18.64; those verses are listed in [CHANGELOG.md](CHANGELOG.md).

## License and credit

- Sanskrit text, IAST and Besant's 1922 translation: **public domain**.
- Meanings, summaries, word glosses and chapter summaries: **CC BY 4.0**. Credit: *"Bhagavad Gita verse data from
  readgita.com"*, with a link to https://readgita.com or to the verse's page.

Details in [LICENSE.md](LICENSE.md). To cite it, use the DOI [10.5281/zenodo.25177259](https://doi.org/10.5281/zenodo.25177259) or [CITATION.cff](CITATION.cff).

Version 1.1.0, 2026-12-31. Corrections are welcome as issues.
