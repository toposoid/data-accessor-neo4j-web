# data-accessor-neo4j-web
This is a WEB API that works as a microservice within the Toposoid project.
Toposoid is a knowledge base construction platform.(see [Toposoid　Root Project](https://github.com/toposoid/toposoid.git))
This microservice get information from Neo4J graph database. outputs the result in JSON.

[![Unit Test And Build Image Action](https://github.com/toposoid/data-accessor-neo4j-web/actions/workflows/action.yml/badge.svg?branch=main)](https://github.com/toposoid/data-accessor-neo4j-web/actions/workflows/action.yml)

## Dependency in toposoid Project

## Requirements
* Docker version 29.4.x, or later
* docker-compose version 5.1.x

## Recommended Environment For Standalone
* Required: at least 3GB of RAM (The maximum heap memory size of the JVM is set to 1G (Application: 1G, Neo4J: 2G))
* Required: at least 4.71G of HDD(Docker Image Size)

## Setup For Standalone
```bssh
docker compose up
```
The first startup takes a long time until docker pull finishes.
## Usage
- Execute the following on the Docker host.

```bash
#For unspecified queries
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /data-accessor-neo4j-web/ {print $1}') bash -c "cd /app/data-accessor-neo4j-web && ./get_test_token.sh") && curl -X POST -H "Content-Type: application/json; charset=utf-8" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}'  -d @- http://localhost:9005/executeQuery << 'EOF'
{
  "query": "CREATE (:SemiGlobalClaimNode{sentenceId: '599ac154-f286-4d59-b665-20d0fa163884', propositionId: 'fbc9781d-eecf-402a-bb87-10de10d886d6', documentId: '51ab4f2d-a985-45d4-9de9-1ed49872a961', sentence: 'TESTの主張1です。'})-[:SemiGlobalEdge{logicType: 'AND'}]->(:SemiGlobalClaimNode{sentenceId: 'd0b0e9e1-1ca2-458d-b42d-7e211bd6e416', propositionId: 'fbc9781d-eecf-402a-bb87-10de10d886d6', documentId: '51ab4f2d-a985-45d4-9de9-1ed49872a961', sentence: 'TESTの主張2です。'})",
  "target": ""
}
EOF
```
#If you want to convert the result to a specific Toposoid object

```bash
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /data-accessor-neo4j-web/ {print $1}') bash -c "cd /app/data-accessor-neo4j-web && ./get_test_token.sh") && curl -X POST -H "Content-Type: application/json; charset=utf-8" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
  "query": "MATCH (n:SemiGlobalClaimNode)-[e:SemiGlobalEdge]-(m:SemiGlobalClaimNode) return n,e,m",
  "target": ""
}' http://localhost:9005/getQueryFormattedResult
```
## Oupput
- For unspecified queries
```json
{"status":"OK","message":""}
```
- If you want to convert the result to a specific Toposoid object
```json
{
  "records": [
    [
      {
        "key": "n",
        "value": {
          "semiGlobalNode": {
            "propositionId": "fbc9781d-eecf-402a-bb87-10de10d886d6",
            "localContextForFeature": {
              "lang": "null",
              "knowledgeFeatureReferences": []
            },
            "sentenceType": 1,
            "documentId": "51ab4f2d-a985-45d4-9de9-1ed49872a961",
            "sentenceId": "599ac154-f286-4d59-b665-20d0fa163884",
            "sentence": "TESTの主張1です。"
          }
        }
      },
      {
        "key": "e",
        "value": {
          "semiGlobalEdge": {
            "sourceId": "0",
            "destinationId": "1",
            "logicType": "AND"
          }
        }
      },
      {
        "key": "m",
        "value": {
          "semiGlobalNode": {
            "propositionId": "fbc9781d-eecf-402a-bb87-10de10d886d6",
            "localContextForFeature": {
              "lang": "null",
              "knowledgeFeatureReferences": []
            },
            "sentenceType": 1,
            "documentId": "51ab4f2d-a985-45d4-9de9-1ed49872a961",
            "sentenceId": "d0b0e9e1-1ca2-458d-b42d-7e211bd6e416",
            "sentence": "TESTの主張2です。"
          }
        }
      }
    ]
  ]
}
```

## Note
* This microservice uses 9005 as the default port.
* If you want to run in a remote environment or a virtual environment, change PRIVATE_IP_ADDRESS in docker-compose.yml according to your environment.

## License
This program is offered under a commercial and under the AGPL license.
For commercial licensing, contact us at https://toposoid.com/contact.  For AGPL licensing, see below.

AGPL licensing:
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.

## Author
* Makoto Kubodera([Linked Ideal LLC.](https://linked-ideal.com/))

Thank you!
