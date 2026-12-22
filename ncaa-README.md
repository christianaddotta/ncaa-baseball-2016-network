# 2016 NCAA Division I Baseball Schedule Network

A weighted network of the 2016 NCAA Division I baseball season. Each team is a node, each pair of teams that played is an edge, and every team is labeled with its conference.

![Network colored by conference](figures/network_by_conferences.png)

*Each dot is a team, colored by conference. Lines connect teams that played each other.*

## What's in the network

- **300 teams** and **3,288 edges** (team pairs that played each other)
- **Edge weight** = number of games the two teams played (8,079 games in total)
- **32 conference labels**, one per team, which can be used as known groups for community detection and network analysis

## What's included

| File | Contents |
|---|---|
| `data/ncaa_2016_nodes.csv` | One row per team: `Id`, `Label` (team name), `conference`, `source_type`, `color_hex` |
| `data/ncaa_2016_edges.csv` | One row per team pair: `Source`, `Target`, `Type`, `Weight`, `same_conference` |
| `data/ncaa_2016_conference_legend.csv` | Conference names, colors, and team counts |
| `data/ncaa_2016.gml` | Full network in GML (names, conferences, weights) |
| `data/ncaa_2016_conference_colored.gexf` | Network for [Gephi](https://gephi.org), with conference colors |
| `figures/network_by_conferences.png` | The figure above, made in Gephi |

## What I did

- Built the network from public game-by-game schedules, turning each team's schedule into weighted team-to-team edges (one edge per pair, weight = games played, with duplicate listings of the same game counted once)
- Mapped every team to its 2016 conference and assigned each conference a color
- Checked the data: unique team IDs, no self-loops, no duplicate edges, no isolated teams, one connected network, and identical weights across the CSV, GML, and GEXF files
- Exported to formats that open directly in Python, Gephi, and spreadsheets

## Quick start

```python
import pandas as pd, networkx as nx

nodes = pd.read_csv("data/ncaa_2016_nodes.csv")
edges = pd.read_csv("data/ncaa_2016_edges.csv")

G = nx.Graph()
G.add_nodes_from((r.Id, {"label": r.Label, "conference": r.conference}) for r in nodes.itertuples())
G.add_weighted_edges_from(edges[["Source", "Target", "Weight"]].itertuples(index=False))
print(G.number_of_nodes(), G.number_of_edges())  # 300 3288
```

## Notes

- Four teams (Florida St., Bryant, Georgetown, Southeast Mo. St.) have no schedule of their own in the source, so their edges come from opponents' schedules. They are marked `opponent_only` in `source_type`.
- NYIT is the only `Independent` team.
- 2016 season only. Games against teams outside Division I are not included.

## Source

Game schedules are derived from [drbryan/ncaa_baseball](https://github.com/drbryan/ncaa_baseball) (`ncaa/csv/ncaa_team_schedules_2016_D1.csv`); that repository does not state a license. This repo contains only derived aggregates, not the original file. Conference membership comes from 2016 conference listings.

*Christian Addotta, Computer Science, Montclair State University*
