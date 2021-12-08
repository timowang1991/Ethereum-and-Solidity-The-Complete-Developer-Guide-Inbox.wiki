# Prerequisites
* docker and docker compose

* Need a metamask account with mnemonic

* infura account and grab the endpoint

<br/><br/>

# Step 1: Create a `.env` file
* contents
```
MNEMONIC="..."
INFURA_ENDPOINT="https://rinkeby.infura.io/v3/...."
```

# Step 2
* run commands
```
docker-compose up
docker exec -it inbox sh

npm run test
node deploy.js
```

# Step 3
* Play around with 
https://rinkeby.etherscan.io/address/{contract_address}