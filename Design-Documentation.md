# Overview
We have a 3 tier application separated in Frontend (CLI), Middleware and Backend. Here you can find all documentation for the differents tiers.

# CLI
The CLI is implemented using the **inquirer** library. For coloring terminal outputs **chalk** is used.

Every button in a menu is realized by implementing the **Command** interface. The elements of a menu are stored in an array of type `Command[]`. The order of elements in the Array equals the displayed order. 
[HelpCommand](https://github.com/amosproj/amos2022ss07-nft-playbook/wiki/Design-Documentation#help-command) and [BackCommand](https://github.com/amosproj/amos2022ss07-nft-playbook/wiki/Design-Documentation#back-command) are a bit special. Please read the documentation for those commands if you want to use them.

Menus are displayed in a loop. This loop must be broken to exit the menu. The **BackCommand** can be used for this.

See **Command.ts** for the implementation of the main menu.

All commands displayed in the main menu are implemented within the **Commands** folder.


## Command Interface
- `name`
The label displayed on the button
- `help`
The help text that is automatically displayed by a parent menu's help command.
- `execute()`
All of a command's functionality is implemented here. This can be either purely functional code or a submenu.


## Help Command
Must be instantiated and then a `Command[]` must be stored in `commandIndex`.
For an example please see **Command.ts**

- `name` Behaves as described in [Command Interface](https://github.com/amosproj/amos2022ss07-nft-playbook/wiki/Design-Documentation#command-interface)
- `help` Currently ignored
- `execute()` prints the help texts of all commands stored in `commandIndex`


## Back Command
This is the only command that needs some parameters `(handler: {run: boolean}, name: string, help: string)`.

See **Command.ts** for an usage example.

- `handler` An object that contains a boolean named `run`. This boolean is used as the loop condition in the parent menu. The back command sets the boolean to false in order to break the loop and thus exit the menu.
- `name` (optional) Behaves as described in [Command Interface](https://github.com/amosproj/amos2022ss07-nft-playbook/wiki/Design-Documentation#command-interface). Defaults to **Back**. In the main menu, **Exit** is set as the name.
- `help` (optional) Sets the help text.


## CliStrings.ts
Contains all strings that are visible to the user. For example button labels, help texts, prompts etc... 
Static texts are just plain strings. Texts that have to be formatted at runtime have to be implemented as functions.





# Middleware
The middleware is a layer that is situated in between the frontend and backend. On one hand side it's use is to abstract from the backend, so that the frontend does not have to cope with the backend's complexity and on other hand it enables the frontend to store the users inputs at a central location, the so called `SettingsData.ts`.

When the frontend wants to call a backend functionality it can do so, by using the corresponding interfaces provided by the middleware. The middleware will then retrieve all necessary information from its central datastructure. This data is then used to execute the blockchain specific operation on the backend. If threre is a result, it is passed backed to the frontend when necessary. 

Another functionality provided by the middleware, is the `PinataClient.ts`. It enables the user to easily upload files to the **I**nter **P**lanetary **F**ile **S**ystem IPFS. To guarantee the persistent Pinning/Accessibility of the image, through IPFS, we use the so called Pinata Service.

## SettingsData.ts
The middleware uses a central datastructure which is composed of a dict of SettingsData-Objects that are mapped to a specific blockchain. Each SettingsData-Object stores a multitude of information for a blockchain like for example **user_private_key**, **blockchain_entry_point** , etc..

The frontend is able to store those values by using **setter-functions** provided by this middleware. When the frontend needs to access those values (for example for validation purposes), it can do so by using corresponding **getter-functions**.

## PinataClient.ts
This service can be addressed by the frontend using the following function: **upload_image()**. This function receives the local file path to an image as a parameter and creates a filestream, which is then passed to the pinataSDK. This SDK then uses **API_KEYS**, provided by the user, to authenticate at the pinata endpoint. After authentification the image is uploaded and pinned by pinata so that it can persistently be accessed through the gloabl IPFS network.




# Backend
## Overview
This is an overview for the backend components. Grey is implemented yet, white is tbd in upcoming sprints (latest Documentation-Version is Sprint 6).

![Components_Backend](https://user-images.githubusercontent.com/58326464/172443082-e094a584-c11a-42a1-ad9c-7bdf70ba030e.png)

## Generic Blockchain interface
The backend is used to abstract from different Blockchains. The Backend provides one single interface (`Blockchain.ts`), which can be used to access multiple Blockchains the same way. Methods like

* `deploy_contract(BlockchainConfig config)`
* `estimate_gas_fee_mint(BlockchainConfig config)`
* `mint_nft(BlockchainConfig config)`
* `read_smart_contract(BlockchainConfig config)`
* `read_user_data_from_smart_contract(BlockchainConfig config)`
* `read_pic_data_from_smart_contract(BlockchainConfig config)`

are offered in a generic way. 

## Generic Blockchain Config
Every method of the listed one aboves needs to runtime a config parameter from a dedicated Blockchain-Type (eg. `EthereumConfig` for minting an NFT to Ethereum using `mint_nft(EthereumConfig)`.

## Dedicated Ethereum implementation
In order to provide functionality for contract and NFT handling on Ethereum a dedicated class `Ethereum.ts` implements `Blockchain.ts`. In this class, all blockchain specific details are encapsulated. Every Method runs asychronisly and holds powerfull errorhandling. With our middleware, we hide completly implementation details for the user (in that case the cli), which leads to an clean and scaling architecture.

## Dedicated Solana implementation
In order to provide functionality for program and NFT handling on Solana a dedicated class `Solana.ts` implements `Blockchain.ts`. In this class, all blockchain specific details are encapsulated. Every Method runs asychronisly. With our middleware, we hide completly implementation details for the user (in that case the cli), which leads to an clean and scaling architecture.

## Dedicated other Blockchain implementations
TBD in later sprints.

## Process of extending the project with more Blockchains
This architecture of the backend enables us to easily expand the project to new Blockchains, just by adding a new driver that is capable of handling that Blockchain (aka implement the 'Blockchain.ts' interface and providing a corresponding Config-class. Considering the agile nature of this project, the so gained expandability might become very useful later on.
