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

`MATCH (n) MATCH (n)-[r]->(m) RETURN n, r, m`

**View node with relations**

`MATCH (n:country {name: 'Switzerland'}) MATCH (m)-[r]-(n) RETURN n, r, m`

**Set node-attributes**

`MATCH (n:country {name: 'Switzerland'}) SET n.contributor = 'Joerg Roth'`
