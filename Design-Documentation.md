# Introduction





# CLI
CLI hauptsächlich mit **inquirer** Bibliothek implementiert. Zur Färbung von Ausgaben wird **chalk** verwendet.

Jedes Element, das in einem Auswahlmenü angezeigt wird ist eine Implementierung des **Command** Interfaces. Die Elemente eines Menüs werden in einem Array des Typs Command[] in der Reihenfolge gespeichert, in der sie angezeigt werden sollen. Siehe **Command.ts** für Beispiel.

Menüs werden in einer loop angezeigt. Diese loop muss gebrochen werden, um das Menü zu verlassen. Dazu kann der **BackCommand** verwendet werden. Für Erklärung siehe **Back Command** weiter unten.

Struktur: Im Ordner **Commands** sind alle Commands implementiert, die im Hauptmenü angezeigt werden. Untermenüs sollten in eigenen Ordnern zusammengefasst werden (z.B. **BlockchainSettings**).

Ein Menü ist primär ein Array vom Typ `Command[]`. Dieses Array enthält Instanzen von Commands in der Reihenfolge, in der sie angezeigt werden sollen. Für **HelpCommand** und **BackCommand** gibt es einiges zu beachten. Näheres dazu steht unten.

Das `Command[]` des Hauptmenüs ist nicht in **main.ts**, sondern in **Command.ts** definiert. Alle anderen Menüs sind immer im jeweiligen Command, der das Menü öffnet, definiert.


## Command Interface
- `name`
Die Beschriftung, die im Menü angezeigt wird, das den Command enthält.
- `help`
Help Text, der automatisch von einem Help Command des Parentmenüs angezeigt wird.
- `execute()`
Hier passiert alles, was der Command machen soll. Hier kann rein funktionaler Code stehen, aber auch ein Untermenü implementiert sein.


## Help Command
Muss instanziert werden und dann muss ein Command[] in `commandIndex` gespeichert werden.
Instanz muss dann ebenfalls in das Command[] des Parentmenüs eingetragen werden.

Für Beispiel siehe **Command.ts**

- `name` verhält sich wie bereits erklärt.
- `help` wird ignoriert
- `execute()` gibt die Help Texte aller Commands aus, die in `commandIndex` gespeichert sind.


## Back Command
Einziger Command, der Parameter im Konstruktor verlangt.

Für Beispiel siehe **Command.ts**

- `handler` ist ein Objekt, welches einen boolean namens `run` beinhalten muss. Dieser boolean wird als loop Bedingung in Menüs verwendet. Der Back Command kann das auf false setzen, um die loop im Menü zu brechen und so das Menü verlassen. Am Anfang eines Untermenüs ist darauf zu achten diesen boolean immer wieder auf true zu setzen, da ein Menü sonst nicht mehr betreten werden kann, wenn es vorher einmal verlassen wurde.
- `name` (optional) setzt den Namen der im Menü angezeigt wird. Defaulted zu **Back**. Im Main Menü wird hier dann z.B. **Exit** gesetzt.
- `help` (optional) setzt den Helptext.


## CliStrings.ts
Enthält alle Strings die für den Nutzer sichtbar sind. Also Buttonbeschriftungen, Helptexte, Prompts usw...
Statische Texte sind einfache Strings. Texte, die zur Laufzeit mit Variablenwerten formatiert werden müssen, müssen als get Funktion umgesetzt werden.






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