# MineNet Authors Atlas

**Open the atlas: https://atlas-science.github.io/MineNet_atlas/**

A map of the people of **MineNet, the ACM Workshop on Mining Network Data**: a workshop on finding something useful in the records of a network, for example an attack among millions of ordinary messages.

- Every circle is a person who took part in MineNet.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at MineNet.
Type a name or a word of a title in the search box.

## Where it was held

MineNet has its own organizers. It met with SIGCOMM in 2005 and 2006 and with SIGMETRICS in 2007.

| Host | Conference | Years in this atlas |
|---|---|---|
| SIGCOMM | The ACM Conference on Data Communication | 2005, 2006 |
| SIGMETRICS | The ACM International Conference on Measurement and Modeling of Computer Systems | 2007 |

## Where the data come from

- The papers and the names of the chairs come from dblp (https://dblp.org/db/conf/minenet/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the talks without a paper.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
