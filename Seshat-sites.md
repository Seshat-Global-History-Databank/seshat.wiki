Seshat websites deployed from this codebase
----------------------

Active deployments of the Seshat website code on the cloud.
All sites are deployed from the https://github.com/Seshat-Global-History-Databank/seshat repository unless otherwise indicated.

| Site | Status | Institution | Cloud Provider | URL | Access | Deployed with | Branch | Django settings | Notes | ssh |
|------|--------|-------------|----------------|-----|--------|---------------|--------|-----------------|-------|-----|
| Live site | Active | CSH | AWS | https://seshat-db.com/ | Majid Benam, Ed Chalstrey | Manual setup | dev | Production | | ssh -i ~/.ssh/id_rsa ubuntu@ec2-16-16-209-137.eu-north-1.compute.amazonaws.com|
| Staging site | Active | CSH | AWS | https://seshatdata.com/ | Majid Benam, Ed Chalstrey, Kalle Westerling | Manual setup | dev | Production | | ssh -i ~/.ssh/id_rsa ubuntu@ec2-16-16-103-221.eu-north-1.compute.amazonaws.com |
| Development site 1 | Inactive | Turing | Azure | http://51.141.239.61:8000/ | Ed Chalstrey | Pulumi | | Local | Currently switched off | |


Other Seshat websites
----------------------

Project site: https://seshatdatabank.info/