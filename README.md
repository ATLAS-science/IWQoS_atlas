# IWQoS Authors Atlas

**Open the atlas: https://atlas-science.github.io/IWQoS_atlas/**

A map of the people of **IWQoS, the IEEE/ACM International Symposium on Quality of Service**. *Quality of service* means
how well a network or a computer service works for its users: a video call without breaks, a web page that opens at
once, a message that surely arrives.

- Every circle is a person who took part in IWQoS.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's IWQoS papers and co-authors.
Type a name or a word of a title in the search box.

## Workshop, then symposium

Until 2012 the full name was **International Workshop on Quality of Service**. In 2013 the workshop became a symposium.
The short name IWQoS stayed, and the numbers go on without a break: IWQoS 2001 was the 9th, IWQoS 2018 the 26th.
So it is one conference.

## What is inside

The meetings of 1997-2026. The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

- **Papers** of the proceedings.
- **Posters**: works of one or two pages, and the short works printed together at the end of the book of 2006.
- **Programmes**: sessions with the works in them for 1998, 2001, 2003-2005, 2020, 2021 and 2024, and for one of the
  three days of 2022; keynotes only for 2009, 2013 and 2023.
- **Workshops** with organizers of their own are atlases of their own: see [WORKSHOPS.md](WORKSHOPS.md).

## Where the data come from

- [dblp](https://dblp.org/db/conf/iwqos/), the computer science bibliography (dump of 2026-12-21, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles.
- [Crossref](https://www.crossref.org/): every year from 2001 was compared with it on 2026-12-22. dblp lacks the years
  1997-2000 and 2002 (174 works) and one paper of 2024; they are in
  `data/sources/extra-iwqos.tsv`. Two papers of 2006 had one author too few.
- [OpenAlex](https://openalex.org/): full first names for the early years, where Crossref often has only first letters.
- The programmes: the announcements of the conference on the mailing list end2end-interest, the pages of the
  conference, and the contents pages of its books. Each file in `data/programs/` names its source.

## What is missing

- The papers of 1993-1996: no list of them is found yet.
- The sessions and chairs of 1997, 1999, 2000, 2002, 2006-2019, 2023, 2025 and 2026, and of two days of 2022.
- The chairs of 2001, 2003 and 2004, and the names of nine sessions of 2020 and 2021.
- About 30 authors of the early years fit no single person in dblp and are written as printed.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/IWQoS_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page |
| `data/programs/iwqos<year>.txt` | the papers and the programme of one meeting, one line each ([format](data/programs/README.md)) |
| `data/workshops.yaml` | the list of the meetings: number, dates, place |
| `data/sources/extra-iwqos.tsv` | the papers that dblp lacks |
| `data/sources/kinds.tsv` | which records are keynotes, posters, panels, or papers of a workshop |
| `data/programme/`, `tools/add_programme.py` | the programmes, and the tool that adds them to the programme files |
| `tools/import_dblp.py` | writes the programme files |
| `<workshop>/data/`, `docs/<workshop>/` | the data and the page of one workshop |
| `tools/import_items.py`, `tools/build_workshops.sh` | write and build the workshops |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
