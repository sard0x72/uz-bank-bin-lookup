# Uzbekistan Card BIN Lookup

Mapping of Uzbek payment card BIN prefixes to issuing banks, covering the two domestic
schemes **UZCARD** and **HUMO**.

Generic BIN databases cover these domestic schemes only partly: bintable, for example, lists
most `8600`/`9860` prefixes under old bank names and shows `561468` with no issuer at all.
That gap is why this list exists.

## Card number structure

Uzbek cards are 16 digits. The scheme is identified by the leading digits, the issuing bank
by the digits immediately after.

| Prefix | Scheme | Notes |
|---|---|---|
| `8600xx` | UZCARD | Original domestic range. Bank = digits 5–6 |
| `5614 68xx` | UZCARD | Newer NFC / instant-issue cards. **8-digit BIN**, bank = digits 7–8 |
| `9860xx` | HUMO | Launched 2019. Bank = digits 5–6 |
| `4xxxxx` / `5xxxxx` | Visa / Mastercard | Use a standard international BIN lookup |

```
UZCARD - 8600 range
  8 6 0 0 5 5 | 12 3456 7890
  └──┬──┘ └┬┘
  UZCARD  bank                    860055 = Asia Alliance Bank

HUMO - 9860 range
  9 8 6 0 0 9 | 12 3456 7890
  └──┬──┘ └┬┘
    HUMO  bank                    986009 = Asia Alliance Bank

UZCARD - 5614 range (8-digit BIN)
  5 6 1 4 6 8 | 1 0 | 1234 5678
  └────┬────┘   └┬┘
    UZCARD      bank              56146810 = Universalbank
```

The `860` in both domestic prefixes is Uzbekistan's ISO country code, but it sits in a
different position in each — a common source of confusion.

**The two UZCARD ranges use different bank indexes.** Universalbank is `860048` on the 8600
range but `10` on the 5614 range. You cannot convert between them. A bank can also hold
**several** `5614` codes (BRB has `04`, `28` and `51`).

## Lookup table — UZCARD (8600) and HUMO (9860)

| Bank | UZCARD `8600xx` | HUMO `9860xx` |
|---|---|---|
| AGROBANK | `860004` | `986003` |
| ALOQABANK | `860031` | `986019` |
| ANORBANK | `860063` | `986060` |
| APEX BANK | — | `986039` |
| ASAKA BANK | `860013` | `986004` |
| ASIA ALLIANCE BANK | `860055` | `986009` |
| AVO BANK _(ex Uzagroexportbank)_ | `860059` | `986031` |
| BUSINESS DEVELOPMENT BANK (BRB) _(ex Qishloq Qurilish Bank)_ | `860009` | `986006` |
| DAVR BANK | `860051` | `986025` |
| GARANT BANK _(ex Savdogar Bank)_ | `860008` | `986014` |
| HAMKOR BANK | `860012` | `986016` |
| HAYOT BANK | — | `986038` |
| HI-TECH BANK **REVOKED** | `860056` | `986028` |
| INFIN BANK | `860053` | `986026` |
| IPAK YO'LI BANK | `860014` | `986017` |
| IPOTEKA BANK | `860033` | `986001` |
| KAPITAL BANK | `860049` | `986010` |
| MADAD INVEST BANK | `860058` | `986032` |
| MIKROKREDITBANK | `860005` | `986013` |
| NBU | `860002` | `986012` |
| O'ZSANOATQURILISH BANK | `860003` | `986002` |
| OCTOBANK _(ex Ravnaq Bank)_ | `860050` | `986024` |
| OPEN BANK _(ex Smart Bank)_ | — | `986037` |
| ORIENT-FINANS BANK | `860057` | `986027` |
| POYTAXT BANK | `860060` | `986033` |
| SADERAT BANK | `860043` | `986030` |
| TBC BANK | `860062` | `986035` |
| TENGE BANK | `860061` | `986034` |
| TRASTBANK | `860030` | `986018` |
| TURKISTON BANK **REVOKED** | `860038` | `986021` |
| TURON BANK | `860011` | `986015` |
| UNIVERSALBANK | `860048` | `986023` |
| UZKDB BANK | `860034` | `986020` |
| UZUM BANK | — | `986036` |
| XALQ BANK | `860006` | `986008` |
| YANGI BANK **REVOKED** | — | `986040` |
| ZIRAAT BANK | `860020` | `986029` |

## Lookup table — UZCARD 5614 (8-digit BINs)

54 codes across 34 banks. ✅ = confirmed by a second source (19 codes); the rest come from
one published directory. The first code listed is the bank's primary one.

| Bank | `5614 68xx` codes |
|---|---|
| AGROBANK | `5614 6801`, `5614 6838` ✅ |
| ALOQABANK | `5614 6887` ✅, `5614 6889` ✅ |
| ANORBANK | `5614 6835` ✅ |
| APEX BANK | `5614 6837`, `5614 6871` |
| ASAKA BANK | `5614 6830`, `5614 6854` |
| ASIA ALLIANCE BANK | `5614 6809`, `5614 6826` ✅ |
| AVO BANK _(ex Uzagroexportbank)_ | `5614 6833` |
| BUSINESS DEVELOPMENT BANK (BRB) _(ex Qishloq Qurilish Bank)_ | `5614 6804`, `5614 6828`, `5614 6851` |
| DAVR BANK | `5614 6805`, `5614 6861` |
| GARANT BANK _(ex Savdogar Bank)_ | `5614 6803` ✅ |
| HAMKOR BANK | `5614 6818` ✅ |
| HAYOT BANK | `5614 6877`, `5614 6888` |
| INFIN BANK | `5614 6831` |
| IPAK YO'LI BANK | `5614 6821` ✅ |
| IPOTEKA BANK | `5614 6812` ✅, `5614 6858` |
| KAPITAL BANK | `5614 6822` ✅ |
| MADAD INVEST BANK | `5614 6832` |
| MIKROKREDITBANK | `5614 6813`, `5614 6827` ✅, `5614 6841` |
| NBU | `5614 6814` ✅, `5614 6819`, `5614 6846` |
| O'ZSANOATQURILISH BANK | `5614 6816` ✅ |
| OCTOBANK _(ex Ravnaq Bank)_ | `5614 6815`, `5614 6823` |
| OPEN BANK _(ex Smart Bank)_ | `5614 6873`, `5614 6886` |
| ORIENT-FINANS BANK | `5614 6829` ✅ |
| POYTAXT BANK | `5614 6808` |
| SADERAT BANK | `5614 6811` |
| TBC BANK | `5614 6834`, `5614 6868` ✅ |
| TENGE BANK | `5614 6817` |
| TRASTBANK | `5614 6824` ✅ |
| TURON BANK | `5614 6807`, `5614 6885` |
| UNIVERSALBANK | `5614 6810` ✅, `5614 6840` ✅ |
| UZKDB BANK | `5614 6825` |
| UZUM BANK | `5614 6836` |
| XALQ BANK | `5614 6802`, `5614 6820` ✅ |
| ZIRAAT BANK | `5614 6806` |

**Unidentified codes:** `56146847`, `56146848` and `56146849` appear on real cards in public
posts, but no source names their bank. If you know, please open an issue.

## Data quality

Every row carries `source` and `confidence` columns in the CSV/JSON.

- **verified** — at least two sources agree, for example a bank code table plus a bank's own
  notice, or a public Telegram post that names the bank next to the card.
- **single-source** — only one source found. Treat as likely, not certain.

Main sources: the UZCARD/HUMO code tables published by
[Банкир кундалиги](https://t.me/bankirkundaligi/2813), a
[directory of UZCARD, UZCARD DUO and HUMO codes](https://www.scribd.com/document/913851443/Bin),
[bintable](https://bintable.com/scheme/UZCARD), bank notices such as
[Ipak Yo'li's](https://en.ipakyulibank.uz/news/suspension-of-issue-of-uzcard-cards-bin-860014xx-from-october-1-2024-i2426),
and labelled posts in public Telegram channels. Only prefixes are recorded here, never full
card numbers, and personal posts are not linked.

`5614 6867`, earlier listed as Tenge Bank, was removed: no source supports it, and the
directory gives Tenge Bank `5614 6817`.

### Renamed banks

BIN aggregators frequently carry pre-rename bank names. A request sent to a defunct name
may bounce. Confirmed renames:

| BIN(s) | Former name | Current name | When |
|---|---|---|---|
| `860050` / `986024` | Ravnaq Bank | Octobank | Aug 2023 |
| `860008` / `986014` | Savdogar Bank | Garant Bank | 2022 |
| `860009` / `986006` | Qishloq Qurilish Bank | Business Development Bank (BRB) | Sep 2023 (PP-292) |
| `860059` / `986031` | Uzagroexportbank | AVO Bank | Aug 2023 |
| `986037` | Smart Bank | Open Bank | 2025 |

### Revoked licences

Cards on these BINs should not be live. Encountering one usually indicates a mistyped or
fabricated number rather than a real account.

| BIN(s) | Bank | Note |
|---|---|---|
| `860038` / `986021` | Turkiston Bank | Licence revoked Oct 2022, liquidated |
| `860056` / `986028` | Hi-Tech Bank | Licence revoked Oct 2022, bankrupt 2023 |
| `986040` | Yangi Bank | Licence revoked 15 Jan 2026 (charter capital) |

## Validation

Uzbek PANs are Luhn-checked. Validate before lookup to catch transcription errors:

```python
def luhn_ok(pan: str) -> bool:
    d = [int(c) for c in pan if c.isdigit()][::-1]
    return sum(x if i % 2 == 0 else (x * 2 - 9 if x * 2 > 9 else x * 2)
               for i, x in enumerate(d)) % 10 == 0
```

## Files

- `uz_card_bin_lookup.csv` — `bin, scheme, bank, former_name, status, note, source, confidence`
- `uz_card_bin_lookup.json` — same data as JSON

## Contributing

**Know a BIN that is not listed here?** This table only grows through people who
work with these cards day to day.

- ⭐ **Star the repo** if it saved you time — it helps others find it.
- 📇 **Submit a BIN.** Open an [issue](https://github.com/sard0x72/uz-bank-bin-lookup/issues)
  or a pull request with:
  - the BIN (`8600xx`, `9860xx`, or `561468xx`)
  - the issuing bank
  - how you confirmed it
  - Or just write me

Second confirmations for `5614` codes without a ✅ are the most useful contribution, since
most banks never publish that prefix. Corrections to existing
rows are just as welcome as new ones.

## Licence

Free for public use.
