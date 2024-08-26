# Legacy Code Snippets

Legacy Code Snippets: This page should contain removed or refactored code that was previously discussed, such as the earlier versions of search components, dropdown logic, and others. The goal is to ensure that any useful code that was removed isn't lost and can be referenced or reused if needed.

### Initial Image Handling Logic

The following snippet showcases how the initial version of the image-handling logic was implemented before being refactored for better performance and reliability.

```javascript
// frontend/src/services/interfaces.js

let nftData = {
    img: imagePath.replace('ipfs://', 'https://ipfs.io/ipfs/'),
    ...nft,
};
outArray.push(nftData);
```

### Alchemy API calls

The following snippets were alchemy API calls that ended up not being useful to continue project creation at the time.

```javascript
// frontend/src/services/interfaces.js

export async function getAlchemyInfo(wallet) {
    const url = process.env.REACT_APP_API_BASE_URL + 'api';
    const options = {
        method: 'GET',
        headers: {
            'Content-Type': 'application/json',
        },
        body: JSON.stringify({ wallet }),
    };
    let response = await fetch(url, options);
    let data = await response.json();
    if (isDevelopment || isLocalhost) {
        console.log('getAlchemyInfo data: ' + data);
    }
    return data;
}

export async function getNFTsForOwner(address) {
    const url = process.env.REACT_APP_API_BASE_URL + 'api/nfts/' + address;
    console.log({ url });
    const options = {
        method: 'GET',
        headers: {
            'Content-Type': 'application/json',
        },
    };
    if (isDevelopment || isLocalhost) {
        console.log({ options });
    }
    let response = await fetch(url, options);
    let data = await response.json();
    if (isDevelopment || isLocalhost) {
        console.log('getNFTsForOwner data: ' + data);
    }
    return data;
}
```

### Attempt at reducing number of times initializing Alchemy 

```javascript
// First attempt at finding a way to reduce the number of times we have to
// create a new Alchemy instance. This is not the way to do it.
static async _alchemySetup() {
    dotenv.config();
    const config = {
        apiKey: process.env.ALCHEMY_API_KEY,
        network: Network.Mainnet,
    };
    const alchemy = new Alchemy(config);
    return alchemy;
}
```