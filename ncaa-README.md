# 2016 NCAA Division I Baseball Schedule Network

A weighted network of the 2016 NCAA Division I baseball season. Each team is a node, each pair of teams that played is an edge, and every team is labeled with its conference.

!\[Network colored by conference](figures/network\_by\_conferences.png)

*Each dot is a team, colored by conference. Lines connect teams that played each other.*

## What's in the network

* **300 teams** and **3,288 edges** (team pairs that played each other)
* **Edge weight** = number of games the two teams played (8,079 games in total)
* **32 conference labels**, one per team, which can be used as known groups for community detection and network analysis

## What's included

|File|Contents|
|-|-|
|`data/ncaa\_2016\_nodes.csv`|One row per team: `Id`, `Label` (team name), `conference`, `source\_type`, `color\_hex`|
|`data/ncaa\_2016\_edges.csv`|One row per team pair: `Source`, `Target`, `Type`, `Weight`, `same\_conference`|
|`data/ncaa\_2016\_conference\_legend.csv`|Conference names, colors, and team counts|
|`data/ncaa\_2016.gml`|Full network in GML (names, conferences, weights)|
|`data/ncaa\_2016\_conference\_colored.gexf`|Network for [Gephi](https://gephi.org), with conference colors|
|`figures/network\_by\_conferences.png`|The figure above, made in Gephi|

## What I did

* Built the network from public game-by-game schedules, turning each team's schedule into weighted team-to-team edges (one edge per pair, weight = games played, with duplicate listings of the same game counted once)
* Mapped every team to its 2016 conference and assigned each conference a color
* Checked the data: unique team IDs, no self-loops, no duplicate edges, no isolated teams, one connected network, and identical weights across the CSV, GML, and GEXF files
* Exported to formats that open directly in Python, Gephi, and spreadsheets

## Quick start

```python
import pandas as pd, networkx as nx

nodes = pd.read\_csv("data/ncaa\_2016\_nodes.csv")
edges = pd.read\_csv("data/ncaa\_2016\_edges.csv")

G = nx.Graph()
G.add\_nodes\_from((r.Id, {"label": r.Label, "conference": r.conference}) for r in nodes.itertuples())
G.add\_weighted\_edges\_from(edges\[\["Source", "Target", "Weight"]].itertuples(index=False))
print(G.number\_of\_nodes(), G.number\_of\_edges())  # 300 3288
```

## Notes

* Four teams (Florida St., Bryant, Georgetown, Southeast Mo. St.) have no schedule of their own in the source, so their edges come from opponents' schedules. They are marked `opponent\_only` in `source\_type`.
* NYIT is the only `Independent` team.
* 2016 season only. Games against teams outside Division I are not included.

## Source

Game schedules are derived from [drbryan/ncaa\_baseball](https://github.com/drbryan/ncaa_baseball) (`ncaa/csv/ncaa\_team\_schedules\_2016\_D1.csv`).

This repo is a derived network built from that data.

Conference membership comes from 2016 conference listings.

*Christian Addotta, Computer Science, Montclair State University*

