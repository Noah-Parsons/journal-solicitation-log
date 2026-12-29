# Journal Solicitation Evidence Log

A record of ten journal solicitations dated 22 to 24 December 2026, received after the posting of one preprint on 17 December 2026, with the criteria for a list of journals.

The page is at https://noah-parsons.github.io/journal-solicitation-log/

No journal is currently listed. Titles are named only after the checks and the 21-day period for reply described on the page.

## Data

`solicitations.csv` holds one row for each email.

| Column | Meaning |
| --- | --- |
| `email` | Number of the email, in order of the record |
| `received` | Date received |
| `days_after_preprint` | Days since the preprint was posted |
| `journal` | Code for the journal |
| `sender_domain` | Code for the sending domain |
| `journal_subject` | Subject of the journal |
| `outside_subject` | Whether the journal lies plainly outside the subject of the preprint, as judged by the compiler |
| `names_preprint` | Whether the email quotes the title of the preprint |
| `deadline_days` | Days from the email to the stated deadline, if one was given |
| `publisher_group` | `G1` if the ISSN register links the journal to websites of the same publishing group |

## Corrections and Replies

Write to parsons.m.noah@gmail.com. Corrections are dated and are not made silently.
