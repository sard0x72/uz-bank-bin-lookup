# Uzbekistan Card BIN Lookup

Mapping of Uzbek payment card BIN prefixes to issuing banks, covering the two domestic
schemes **UZCARD** and **HUMO**.

Generic BIN databases (binlist.net, binlist.io, freebinchecker, bintable) carry **no data**
for `8600`/`9860` — these are domestic closed-loop schemes outside the global ISO/IEC 7812
issuer registry. That gap is why this list exists.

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
  8 6 0 0 5 5 | 1234 5678 90
  └──┬──┘ └┬┘
  scheme  bank                    860055 = Asia Alliance Bank

HUMO - 9860 range
  9 8 6 0 0 9 | 1234 5678 90
  └──┬──┘ └┬┘
  scheme  bank                    986009 = Asia Alliance Bank

UZCARD - 5614 range (8-digit BIN)
  5 6 1 4 6 8 | 1 0 | 1234 5678
  └────┬────┘   └┬┘
    UZCARD      bank              56146810 = Universalbank
```

The `860` in both domestic prefixes is Uzbekistan's ISO country code, but it sits in a
different position in each — a common source of confusion.

**The two UZCARD ranges use different bank indexes.** Universalbank is `860048` on the 8600
range but `10` on the 5614 range. You cannot convert between them.

## Lookup table — UZCARD (8600) and HUMO (9860)

| Bank | UZCARD `8600xx` | HUMO `9860xx` |
|---|---|---|
| AGROBANK | `860004` | `986003` |
| ALOQABANK | `860031` | `986019` |
| ANORBANK | — | `986060` |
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
| SADERAT BANK **UNVERIFIED** | `860043` | `986030` |
| TBC BANK | — | `986035` |
| TENGE BANK | — | `986034` |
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

Coverage here is poor: almost no bank publishes its `5614` prefix.

| BIN | Bank | Status | Confidence |
|---|---|---|---|
| `56146803` | GARANT BANK _(ex Savdogar Bank)_ | active | verified |
| `56146810` | UNIVERSAL BANK | active | verified |
| `56146822` | KAPITAL BANK | active | verified |
| `56146818` | HAMKOR BANK | active | verified |

## Data quality

Every row carries a `source` column in the CSV/JSON. Two kinds of confirmation appear:

- **Public source** — the issuing bank or scheme operator publishes the prefix
  (e.g. `56146810`, stated on universalbank.uz in RU/EN/UZ).
- **Field-confirmed** — attributed through casework by the maintainer, with no public
  source located. Most `5614` rows are of this kind, since almost no bank publishes
  its `5614` prefix.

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
| `986040` | Yangi Bank | Licence revoked (charter capital) |

### Known gaps

- Unassigned or unknown HUMO prefixes remain within `986000`–`986099`
- ~30 gaps inside the observed `860002`–`860060` UZCARD span
- `5614` coverage is 4 of ~30 banks
- `860043` / `986030` (Saderat Bank) is unverified — not on HUMO's current member list

Do not infer a bank from an adjacent BIN. Adjacency carries no meaning.

## Validation

Uzbek PANs are Luhn-checked. Validate before lookup to catch transcription errors:

```python
def luhn_ok(pan: str) -> bool:
    d = [int(c) for c in pan if c.isdigit()][::-1]
    return sum(x if i % 2 == 0 else (x * 2 - 9 if x * 2 > 9 else x * 2)
               for i, x in enumerate(d)) % 10 == 0
```

## Files

- `uz_card_bin_lookup.csv` — `bin, scheme, bank, former_name, status, note, source`
- `uz_card_bin_lookup.json` — same data as JSON

## Sources

- [bincheck.io](https://bincheck.io/country/uz) — primary source for 8600/9860 bank-level BINs
- [HUMO payment system — member banks](https://humocard.uz/ru/card-holders/banks/)
- [UZCARD scheme rules (PDF)](https://api.uzcard.uz/wp-content/uploads/2024/10/Pravila_PC_UZCARD_ru.pdf)
- [Universalbank — UZCARD](https://universalbank.uz/ru/cards/uzcard) — source for `56146810`
- [Central Bank of Uzbekistan](https://cbu.uz/ru/credit-organizations/banks/)
- Rename and licence coverage: [Gazeta.uz](https://www.gazeta.uz/), [Spot.uz](https://www.spot.uz/)

## Caveat

BIN allocations drift — banks merge, licences are revoked, ranges are reassigned. Re-verify
before relying on any row. This list contains no cardholder data: BINs are issuer prefixes
printed on every card and are not sensitive.

## Licence

Public domain (CC0). Compiled from public sources.
