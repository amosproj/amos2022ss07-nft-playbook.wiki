# Introduction
The NFT-playbook is a command line tool written in TypeScript. The goal of the tool is to make the process of minting new NFTs as easy as possible. Currently only Ethereum is supported but more is on the way. There are multiple independet steps required in order to mint a NFT. You need a smart contract on which to mint the NFT. You need a file that the NFT should point to. This file needs to be stored somewhere first.

NFT-playbook combines all these functionalities into one simple tool.

So you can easily:
1. Upload a file to IPFS via Pinata
1. Deploy a new smart contract
1. Mint new NFTs on a smartcontract

Every function can be used independently. So if you just want to upload a file to IPFS, you can do that. But if you want to upload and afterwards use it to mint a NFT, the NFT-playbook tries to make this as easy as possible for you.

# Mint NFT without any prerequsites
1. (optional) Select **IPFS/Pinata** from the main menu
1. (optional) Provide your Pinata API Key and API Secret
1. (optional) Provide the path to the file you want to upload
1. Select **Blockchain Settings**
1. Select all the blockchains on which you want to mint the NFT at the same time and with the same values
1. Select how to authenticate (currently only private key supported)
1. Provide the address of an existing smart contract on which to mint or choose to deploy a new contract
1. Select **NFT Minting**
1. Provide a name for the NFT
1. Provide a link that the NFT should point to or just confirm if you uploaded a file to IPFS before selecting **NFT Minting**
1. Provide all the additional blockchain specific required values that the tool asks for
1. Double-check the summary and confirm to mint

# settings.json
This file holds some additional settings that are relavent for every blockchain you want to mint an NFT on.
Currently there are only 2: Ethereum and Solana.

Structure:
1. `config` is an array that holds information for every blockchain.
   1. `blockchain` blockchain name.
   2. `settings` 
      1. `GAS_LIMIT` a gas fee limit that you can set
      2. `endPoint` the URI or chainID to the Ethereum network. Can be set for testing purposes. E.g. to the address of some test network or localhost
2. `log_file` path to the file that shall be used for logging.

# .env
This file can hold environment variables and must not be added to the git repository. Hence, you always have to create this file yourself.
Currently the NFT-playbook reads two variables from this file:
1. `PINATA_API_KEY`
1. `PINATA_API_SEC`

If these variables are not set in the `.env` file, the cli will ask for the values at runtime.

# logfile
The NFT-playbook writes a log to the file specified in [settings.json](https://github.com/amosproj/amos2022ss07-nft-playbook/wiki/User-Documentation#settingsjson).
Events that are logged include:
1. **IPFS/Pinata:** file uploads; IPFS Hash
1. **NFT Minting:** successful mint; failed mint

# Bulk Minting
It is possible to bulk-mint NFTs by providing an JSON corresponding to the following format:
```json
{
      "name": "NAME",
      "path": "Path to Object",
      "blockchains": [
        {
          "name": "Ethereum",
          "receiver": "##############"
        },
        {
          "name": "Solana",
          "receiver": "##############"
        }
      ]
    }
```
This file can then be loaded into the program using the bulk-mint submenu. The file will then be used to execute the simultaneous minting of the contained NFTs.
This process of bulk-minting enables the user to run automtic minting of a very large amount of NFTs and therefore supports the use of this tools for automation purposes.

