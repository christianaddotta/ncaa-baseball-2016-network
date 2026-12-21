# 2016 NCAA Division I Baseball Schedule Network

A weighted network of the 2016 NCAA Division I baseball season, built as a benchmark dataset for community detection research. Each team is a node, each pair of teams that played is an edge, and each team's conference serves as ground truth.

![Network colored by conference](figures/network_by_conferences.png)

*Teams colored by conference. Layout: ForceAtlas 2 in Gephi. Node size = number of opponents.*

**Author:** Christian Addotta, Computer Science, Montclair State University (May 2027)
**Context:** Created for community detection research at the Algorithmic Intelligence Lab, Montclair State University.

## At a glance

| | |
|---|---|
| Teams (nodes) | 300 (296 with their own schedule, 4 opponent-only) |
| Team pairs that played (edges) | 3,288 |
| Games (total edge weight) | 8,079 |
| Conference labels | 32 |
| Edges within one conference | 36.4% of edges, 48.9% of games |
| Modularity of the conference labels | 0.454 (weighted) |

## What the data means

- **Node:** a Division I baseball team, labeled with its 2016 conference.
- **Edge:** two teams played each other at least once (undirected).
- **Weight:** number of games the two teams played against each other. Each game usually appears on both teams' schedules, so for each date and team pair the larger of the two listing counts is used, then summed.
- **Conference:** 31 conferences plus NYIT, the only `Independent` team.

## Files

| File | Contents |
|---|---|
| `data/ncaa_2016_nodes.csv` | `Id, Label, conference, source_type, color_hex` |
| `data/ncaa_2016_edges.csv` | `Source, Target, Type, Weight, same_conference` (team names are in the nodes file) |
| `data/ncaa_2016_conference_legend.csv` | conference to color, with team counts |
| `data/ncaa_2016.gml` | the whole graph in one file (names, conferences, colors) |
| `data/ncaa_2016_conference_colored.gexf` | the graph with colors, ready to open in [Gephi](https://gephi.org) |
| `figures/network_by_conferences.png` | the figure above |

## Quick start

```python
import pandas as pd
import networkx as nx

nodes = pd.read_csv("data/ncaa_2016_nodes.csv")
edges = pd.read_csv("data/ncaa_2016_edges.csv")

G = nx.Graph()
for r in nodes.itertuples():
    G.add_node(r.Id, label=r.Label, conference=r.conference)
for r in edges.itertuples():
    G.add_edge(r.Source, r.Target, weight=r.Weight)

print(G.number_of_nodes(), G.number_of_edges())  # 300 3288
```

## Known quirks

- **Opponent-only teams:** Florida St., Bryant, Georgetown, and Southeast Mo. St. have no schedule of their own in the source, so their edges come from other teams' schedules. Their counts are in the normal range.
- **NYIT** is the only `Independent` team (a conference of one). Report scores with and without it.
- Games against teams outside the D-I list are not included.
- One season (2016) only. Weight counts games, not wins or margins.

## Goals

- Use this network as one benchmark in a set of sample networks, and record how community detection methods score on it (NMI, ARI, and modularity).
- Support the lab's work on improving community detection by providing a network with real ground truth.
- Expand the repo with the baseline results and a reproducible notebook.

## What I did and learned

- **Turned raw schedules into a network:** started from a public game-by-game schedule dataset, de-duplicated games listed on both teams' schedules, summed them into edge weights, and mapped every team to its conference.
- **Checked the data:** confirmed that IDs, weights, and conference labels agree across the CSV, GML, and GEXF files, and that the graph has no duplicates, self-loops, or isolated teams.
- **Worked with network tools:** NetworkX for analysis, Gephi for layout and visualization, and standard graph formats (GML, GEXF).
- **Learned to document data for others:** defining what a weight means, listing limitations honestly, and making the data usable in a few lines of code.
- **Learned the basics of community detection evaluation:** why ground-truth labels matter, and how modularity, NMI, and ARI compare detected groups to known ones.

## Source

- **Game schedules:** the 2016 Division I team schedules dataset in [drbryan/ncaa_baseball](https://github.com/drbryan/ncaa_baseball) (`ncaa/csv/ncaa_team_schedules_2016_D1.csv`). Please see that repository for its terms of use.
- **Conference membership:** 2016 conference listings (WarrenNolan archive). The NCAA 2016 tournament automatic-bid page confirms the conference structure.

## Roadmap

- [ ] Compare Louvain communities to the conference labels (NMI, ARI, modularity)
- [ ] Colab notebook to reproduce the comparison
- [ ] Add more community detection methods and networks to the benchmark
