# Journal Solicitation Evidence Log

A record of eighteen journal solicitations and one award invitation received between 22 and 29 December 2026, with the criteria for a list of journals. Thirteen of the solicitations cite one preprint posted on 17 December 2026.

The page is at https://noah-parsons.github.io/journal-solicitation-log/

No journal is currently listed. Titles are named only after the checks and the 21-day period for reply described on the page.

## Data

`solicitations.csv` holds one row for each email.

| Column | Meaning |
| --- | --- |
| `email` | Number of the email, in order of sending |
| `received_utc` | Date, in UTC |
| `days_after_preprint` | Days since the preprint was posted, for emails that cite it |
| `journal` | Code for the journal; blank for the award invitation |
| `sender` | Code for the sending domain or, for free mail services, the account |
| `journal_subject` | Subject of the journal |
| `outside_subject` | Whether the journal lies plainly outside the subject of the paper cited, as judged by the compiler; blank if no paper was cited |
| `paper_cited` | `preprint`, `earlier article`, `later article` or `none` |
| `deadline_days` | Days from the email to the stated deadline, if one was given |
| `publisher_group` | `G1` if the ISSN register links the journal to websites of the same publishing group |

`checksums.csv` holds the SHA-256 checksum of each message file and its PDF copy. The numbers match the `email` column. The files themselves are not published.

## Corrections and Replies

Write to parsons.m.noah@gmail.com. Corrections are dated and are not made silently.
