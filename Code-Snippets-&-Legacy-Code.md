# Legacy Code Snippets

Legacy Code Snippets: This page should contain removed or refactored code that was previously discussed, such as the earlier versions of search components, dropdown logic, and others. The goal is to ensure that any useful code that was removed isn't lost and can be referenced or reused if needed.

### WalletContainer

These snippets were from the original concept of users having to connect their wallets to login.

```javascript
// frontend/src/components/Header/WalletContainer.jsx

import React, { useState, useRef, useEffect } from 'react';
import { useLocation } from 'react-router-dom';

import {
    connectWallet,
    disconnectWallet,
    formatAddress,
} from '../../utilities/walletUtility';
import {
    WalletBody,
    WalletButton,
    Dropdown,
    DropdownButton,
} from './WalletContainer.styles';

const WalletContainer = ({
    signerAddress,
    walletAddress,
    setWalletAddress,
    setSigner,
    setIsConnected,
    isConnected,
}) => {
    let location = useLocation();
    const dropdownRef = useRef(null);
    const [showDropdown, setShowDropdown] = useState(false);

    // Detect if wallet is already connected
    useEffect(() => {
        if (signerAddress) {
            setWalletAddress(formatAddress(signerAddress));
        }

        if (location.state.signer) {
            setWalletAddress(formatAddress(location.state.signer.address));
        }

        // Cannot set isWalletConnected here to false because it will disconnect everytime the page loads.

        // eslint-disable-next-line react-hooks/exhaustive-deps
    }, []);

    // Detect wallet change
    useEffect(() => {
        if (window.ethereum) {
            window.ethereum.on('accountsChanged', (accounts) => {
                if (accounts.length > 0) {
                    setWalletAddress(formatAddress(accounts[0]));
                    localStorage.setItem('walletAddress', accounts[0]);
                } else {
                    handleDisconnectWallet();
                }
            });
        }
        // eslint-disable-next-line react-hooks/exhaustive-deps
    }, []);

    // Dropdown logic
    useEffect(() => {
        if (showDropdown) {
            document.addEventListener('mousedown', handleClickOutside);
        } else {
            document.removeEventListener('mousedown', handleClickOutside);
        }

        return () => {
            document.removeEventListener('mousedown', handleClickOutside);
        };
    }, [showDropdown]);

    // Close dropdown when clicking outside
    const handleClickOutside = (event) => {
        if (
            dropdownRef.current &&
            !dropdownRef.current.contains(event.target)
        ) {
            setShowDropdown(false);
        }
    };

    // Connect wallet
    const handleConnectWallet = async () => {
        const { signature, signer } = await connectWallet();
        if (signature) {
            setIsConnected(true);
            setWalletAddress(formatAddress(signer.address));
        }
    };

    // Disconnect wallet
    const handleDisconnectWallet = async () => {
        await disconnectWallet();
        setIsConnected(false);
        setWalletAddress('');
        setSigner('');
        setShowDropdown(false);
        location.state.signer = '';
    };

    return (
        <WalletBody ref={dropdownRef}>
            <WalletButton
                onClick={
                    isConnected
                        ? () => setShowDropdown(!showDropdown)
                        : handleConnectWallet
                }
            >
                {isConnected ? `Wallet: ${walletAddress}` : 'Connect Wallet'}
            </WalletButton>
            {showDropdown && (
                <Dropdown>
                    <DropdownButton onClick={handleDisconnectWallet}>
                        Disconnect
                    </DropdownButton>
                </Dropdown>
            )}
        </WalletBody>
    );
};

export default WalletContainer;

import styled from 'styled-components';

export const WalletBody = styled.div`
    display: flex;
    justify-content: right;
    align-items: center;
    position: relative;

    @media (max-width: 768px) {
        flex-direction: column;
        align-items: flex-start;
    }
`;

export const WalletButton = styled.button`
    padding: 10px 20px;
    font-size: 1em;
    color: #ffffff;
    background-color: #8a2be2;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    transition: background-color 0.3s ease, box-shadow 0.3s ease;

    &:hover {
        background-color: #7a1ed2;
        box-shadow: 0 0 10px #7a1ed2;
    }
`;

export const Dropdown = styled.div`
    position: absolute;
    top: calc(100% + 10px);
    right: 0;
    background-color: #2a2a2a;
    min-width: 160px;
    box-shadow: 0px 8px 16px 0px rgba(138, 43, 226, 0.7);
    padding: 12px 16px;
    z-index: 1;
    border-radius: 10px;
    color: white;
`;

export const DropdownButton = styled.button`
    background-color: #8a2be2;
    color: white;
    padding: 10px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    transition: background-color 0.3s ease, box-shadow 0.3s ease;
    width: 100%;

    &:hover {
        background-color: #7a1ed2;
        box-shadow: 0 0 10px #7a1ed2;
    }
`;


```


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

### Removing unused API calls

```javascript
// backend/controllers/nftController.js

/**
 * This function is used to get the NFTs for a given address. It will
 * return an array of NFTs that are owned by the address.
 * @param {*} req params should contain the address of the owner
 * @param {*} res response will contain an array of NFTs owned by the address
 */
static async apiGetNFTsForOwner(req, res) {
    const config = {
        apiKey: process.env.ALCHEMY_API_KEY,
        network: Network.Mainnet,
    };
    const alchemy = new Alchemy(config);
    const address = req.params.address;
    try {
        // nfts["pageKeys"] will have a value if address has over 100 nfts,
        // look up how to submit request for next page of nfts
        const nfts = await alchemy.nft.getNftsForOwner(address);

        const numNfts = nfts['totalCount'];
        if (numNfts === 0) {
            res.json({
                message: `No NFTs found for owner ${address}`,
                status: 204,
            });
            return;
        }

        const nftList = nfts['ownedNfts'];
        // let i = 1;
        // let junkNfts = 0;
        const nftResults = [];
        for (let nft of nftList) {
            if (nft['name']) {
                nftResults.push(nft);
                // i++;
                // } else {
                //     junkNfts++;
            }
        }

        res.json(nftResults);
    } catch (error) {
        console.log(error);
        res.status(500).json({
            error: error,
            message: `Failed to get NFTs for owner ${address}`,
        });
    }
}
```

```javascript
// backend/routes/router.js


router
    .route('/nfts/:address')
    .get(validateAddress, NFTController.apiGetNFTsForOwner);
```

```javascript
// frontend/src/services/alchemy.js

async getAlchemyInfo(wallet) {
    if (isDevelopment || isLocalhost) {
        console.log('AlchemyDataService.getAlchemyInfo called');
    }
    return axios.post(BASE_URL, { wallet });
}

async getNFTsForOwner(address) {
    if (isDevelopment || isLocalhost) {
        console.log('AlchemyDataService.getNFTsForOwner called');
    }
    return axios.get(BASE_URL + '/nfts/' + address);
}
```

### walletUtility.js when there was a wallet connection gate to site

```javascript
// frontend/src/utilities/walletUtility.js

import { JsonRpcSigner, ethers } from 'ethers';

export async function connectWallet() {
    let provider;

    if (window.ethereum == null) {
        console.log('MetaMask not installed; using read-only defaults');
        provider = ethers.getDefaultProvider();
    } else {
        try {
            provider = new ethers.BrowserProvider(window.ethereum);
            await provider.send('eth_requestAccounts', []);
            let signer = await getSigner(provider);

            let currentDate = new Date();
            let signature = await signer.signMessage(
                `Hello, Citizen! \nYou are logging into the Neo Tokyo Lore Generator on ${currentDate}!`
            );

            await setLocalStoredAddress(signer.address);
            return { signature, signer };
        } catch (error) {
            console.error(`User denied account access: ${error}`);
            return { signature: null, signer: null };
        }
    }
}

export async function disconnectWallet() {
    removeLocalStoredAddress();
}

export const formatAddress = (address) => {
    if (!address) return 'Ooops! Something went wrong!';

    return `${address.slice(0, 7)}...${address.slice(-5)}`;
};

async function getSigner(provider) {
    let localAddress = window.localStorage.getItem('walletAddress');
    if (localAddress) {
        return new JsonRpcSigner(provider, localAddress);
    } else {
        return await provider.getSigner();
    }
}

async function setLocalStoredAddress(address) {
    window.localStorage.setItem('walletAddress', address);
}

async function removeLocalStoredAddress() {
    window.localStorage.removeItem('walletAddress');
}
```


