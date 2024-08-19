### Some numbers and facts
see [Technical data](https://cdn.prod.website-files.com/6610083a680732599bb1db44/66be13ec8495526a8fcff4de_QuantActions%20Technology_Technical%20Data_PDF%20on%20web.pdf)

###  Can a user have multiple devices?
On Android, the user can collect data on multiple devices. All data is analysed together, and output provided to each of the devices. For iOS, this feature is not yet available.

### How does the data collection affect the phone battery?
Although our solution runs constantly in the background, it can be integrated in a power efficient way that uses less than 2% of the user’s phone battery and does not impact the user’s phone speed.

### What’s the size of the SDK?
The SDK will increase the size of your app (generated APK or AAB) of about 300KB (depending on your settings for minification). The SDK contains collecting and retrieving data only, data processing happens in the QA cloud.

### How much data has to be stored on the user’s phone?
The data collected on the user’s phone is transmitted securely to our server and only temporarily stored on the device. When the server acknowledges the successful backup of the data the local copy is deleted, depending on the use of the phone and on the presence or absence of connectivity. The data on the user’s phone could potentially amount to roughly 10MB for 1 year of recording in the unlikely event that no synchronization was to happen before that time. 

### How and when is the data transferred to the QuantActions cloud?
The data collected is transferred tentatively once per hour, if no data has been recorded in the past hour, no synchronization is attempted. To maximize reliability, data is transferred using any available network. 

### How much data is transferred from the user’s phone to the QuantActions cloud and back?
Our solution is very data efficient: data syncing requires very little data usage, ranging from a few KB to a few MB per month, i.e. the size of a single photo captured by a mobile phone camera. One year of user data is approximately 10MB in size. The data retrieved from our servers, containing metrics and insights, amounts to about 6KB per synchronization. The data can be requested via SDK on demand. Considering the update time of our algorithms, we recommend a refresh rate of about 4 hours. 
