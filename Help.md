# opencypher

http://www.opencypher.org/

# agensgraph

## Manual

http://bitnine.net/documentations/quick-guide-1-3.html

# agensbrowser-web

## Manual

http://bitnine.net/documentations/agensbrowser-manual-1.0-en.pdf 

# Useful cypher-commands

**View all nodes and edges**

`MATCH (n) MATCH (n)-[r]->(m) RETURN n, r, m;`

**View node with all relations**

`MATCH (n:country {name: 'Switzerland'}) MATCH (m)-[r]-(n) RETURN n, r, m;`

**View node with relations to node**

`MATCH (n:country {name: 'Switzerland'}) MATCH (m)-[r]->(n) RETURN n, r, m;`

**View node with relations from node**

`MATCH (n:country {name: 'Switzerland'}) MATCH (n)-[r]->(m) RETURN n, r, m;`

**Set node-attributes**

`MATCH (n:country {name: 'Switzerland'}) SET n.contributor = 'Joerg Roth';`

**Remove node-attributes**

`MATCH (n:country {name: 'Switzerland'}) REMOVE  n.contributor;`

**Set edge-attribute**

`MATCH (:country {name: 'Switzerland'})-[r:belongs_to]->(:continent {name: 'Europe'})
SET r.contributor = 'Joerg Roth';`

**Remove edge-attribute**

`MATCH (:country {name: 'Switzerland'})-[r:belongs_to]->(:continent {name: 'Europe'}) REMOVE r.contributor;`

** Shortest Path**

`MATCH (p:person { name: 'Benjamin Franklin' }),(c:"order" { name: 'Knights Templar' }), s = shortestPath((p)-[*..15]-(c)) RETURN s;`

