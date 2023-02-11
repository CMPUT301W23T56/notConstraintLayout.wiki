###  PlayerProfile

| Responsibilities | Collaborates  |
| ------------- |------------- |
|Displays total points user have|QRCode|
|Shows unique username| User|
|Shows the contact information| |
|Can edit contact information| |

### Camera

| Responsibilities | Collaborates  |
| ------------- |------------- |
|Scan QR codes | User|
|Save the QR to the wallet| QR Code | QRCode|
|To ensure if the QR code is readable or not|GeoLocation|

### GeoLocation

| Responsibilities | Collaborates  |
| ------------- |------------- |
|To store the location of scanned QR codes|QRCode|
||User|

### Map

| Responsibilities | Collaborates  |
| ------------- |------------- |
|Show QR codes nearby|User|
|Stores location of nearby QR codes| QR code|
|Show the point of nearby QR code| Geo location|
|Show the point of nearby QR code| Wallet|

### QR code

| Responsibilities | Collaborates  |
| ------------- |------------- |
|Should be readable| User|
|They should have a unique readable name| Map| 
|They should have visual representation | Camera|
|Should have its location displayed in the map| Wallet|
|Should have some points| Photo|
|Ask player if they want to save its location to not|


### Wallet

| Responsibilities | Collaborates  |
| ------------- |------------- |
|Stores QR code|User|
|Get access from camera to store the QR code| QR code|
|Store the photo| Camera|
||GeoLocation|
||Photo|


### Photo

