# The workshops

These workshops were held together with IWQoS and have organizers of their own, so each has an atlas of its own.
Their papers and talks are not counted as IWQoS works. The years are those found so far.
One more workshop, NetGenAI-QoS (Networking for Generative AI: QoS Challenges from GPU Clusters), met with IWQoS 2026 too; its programme is not found yet.

| Workshop | Full name | With IWQoS | Where it is |
|---|---|---|---|
| [GCNI](https://atlas-science.github.io/IWQoS_atlas/gcni/) | Workshop on Generative Cloud-Network Infrastructure | 2026 | folder `gcni/` here |
| [QSP-AI-MetaTwin](https://atlas-science.github.io/IWQoS_atlas/qspai/) | Workshop on QoS-Aware Security and Privacy for AI-Driven Digital Twin and Metaverse Systems | 2026 | folder `qspai/` here |
| [ELASTICNETS](https://atlas-science.github.io/ELASTICNETS_atlas/) | International Workshop on Elastic Networks Design and Optimisation | 2017 | [ELASTICNETS_atlas](https://github.com/ATLAS-science/ELASTICNETS_atlas): also with ONDM 2016 |

The data of a workshop are two tables, `<workshop>/data/sources/editions.tsv` and `items.tsv`. To rebuild one:
`ATLAS_SUB=gcni python3 tools/import_items.py`, then `sh tools/build_workshops.sh`.
