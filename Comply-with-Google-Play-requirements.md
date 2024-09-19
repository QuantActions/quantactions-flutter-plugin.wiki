This page offers a collection of useful links and brief summaries to assist you in navigating key regulatory requirements. While these resources aim to assist with compliance efforts, they are not exhaustive. You remain fully responsible for ensuring your app complies with all applicable laws and regulations. No guarantees are made regarding the completeness or accuracy of the information provided.<br/>
<br/>
The section [Foreground service](#Foreservice) is relevant because the QA SDK uses the foreground type 'health' to run data collection, and the section Personal and sensitive data is important because the inventory of other apps on the device, which is collected by the QA SDK, also counts as sensitive data.

# Health Apps
[Health app categories and additional information - Play Console Help (google.com)](https://support.google.com/googleplay/android-developer/answer/13996367) <br/>
[Health Content and Services - Play Console Help (google.com)](https://support.google.com/googleplay/android-developer/answer/12261419?sjid=16455253245599904610-EU) <br/>

# <a name="Forservice"></a> Foreground service
This section is relevant because the QA SDK uses the foreground type 'health' to run data collection.<br/><br/>
For reference: [Understanding foreground service and full-screen intent requirements - Play Console Help (google.com)](https://support.google.com/googleplay/android-developer/answer/13392821?hl=en)<br/>

With the exceptions of systemExempted and shortService foreground service types, apps are only allowed to declare a foreground service permission if the use:
1.	Provides a feature that is beneficial to the user and **relevant to the core functionality of the app**. 
2.	Is **initiated by the user or is user perceptible** (for example, audio from playing a song, cast media to another device, accurate and clear user notification, user request to upload a photo to the cloud). <br/>
_From Google Play FAQ: What does "user perceptible" mean? User perceptible means that the user should be aware that a foreground service task is running on their device. Users can be considered aware if they initiate the action themselves; for example, the user might play a song or track a run. Your app can also make users aware of an ongoing foreground service by presenting a clear and accurate notification in the task bar on the device._
3. Can be terminated or **stopped** by the user. <br/>
4. Can’t be interrupted or deferred by the system without causing a negative user experience or **causing the user anticipated feature to not work as intended** (for example, a phone call needs to start immediately and can’t be deferred by the system). <br/>
5. Runs only for **as long as necessary** to complete the task. 
<br/>

# Personal and sensitive data
This section is relevant because the **inventory of other apps on the device**, which is collected by the QA SDK, counts as sensitive data.<br/><br/>
For reference: [User Data - Play Console Help (google.com)](https://support.google.com/googleplay/android-developer/answer/10144311?visit_id=638623363999169498-3223923956&rd=1)<br/>

Personal and sensitive user data includes, but isn't limited to, personally identifiable information, financial and payment information, authentication information, phonebook, contacts, [device location](https://developer.android.com/training/location), SMS and call-related data, [health data](https://support.google.com/googleplay/android-developer/answer/10787469#type-health-info&zippy=data-types), [Health Connect](https://support.google.com/googleplay/android-developer/answer/9888170#ahp) data, **inventory of other apps on the device**, microphone, camera, and other sensitive device or usage data.<br/>

In cases where your app’s access, collection, use, or sharing of **personal and sensitive user data** may **not be within the reasonable expectation of the user** of the product or feature in question (for example, if data collection occurs in the background when the user is not engaging with your app), you must meet the following requirements:<br/>
## Prominent disclosure <br/>
You must provide an in-app disclosure of your data access, collection, use, and sharing.<br/>
The in-app disclosure:<br/>
•	Must be within the app itself, not only in the app description or on a website;<br/>
•	Must be displayed in the normal usage of the app and not require the user to navigate into a menu or settings;<br/>
•	Must describe the data being accessed or collected;<br/>
•	Must explain how the data will be used and/or shared;<br/>
•	Cannot only be placed in a privacy policy or terms of service; and<br/>
•	Cannot be included with other disclosures unrelated to personal and sensitive user data collection.<br/>
## Consent and runtime permissions <br/>
Requests for in-app user consent and runtime permission requests must be immediately preceded by an in-app disclosure that meets the requirement of this policy. <br/>
The app's request for consent:<br/>
•	Must present the consent dialog clearly and unambiguously;<br/>
•	Must require affirmative user action (for example, tap to accept, tick a check-box);<br/>
•	Must not interpret navigation away from the disclosure (including tapping away or pressing the back or home button) as consent;<br/>
•	Must not use auto-dismissing or expiring messages as a means of obtaining user consent; and<br/>
•	Must be granted by the user before your app can begin to collect or access the personal and sensitive user data.<br/><br/>
To meet policy requirements, it’s recommended that you reference the following example format for Prominent Disclosure when it’s required:<br/>
_1.	“[This app] collects/transmits/syncs/stores [type of data] to enable  ["feature"], [in what scenario]."_<br/>
_2.	Example: “Fitness Funds collects location data to enable fitness tracking even when the app is closed or not in use and is also used to support advertising.”_<br/>
_3.	Example: “Call buddy collects read and write call log data to enable contact organization even when the app is not in use.”<br/><br/>_

Figma examples:<br/>
[Example 1](https://www.figma.com/design/AdTt3CvmH3UyyPEcKhjzor/UI-samples_SDK-Clients-and-Partners?node-id=5106-8080&node-type=frame&t=tdoyHRNGZxwpFsgf-0)<br/>
[Example 2](https://www.figma.com/design/AdTt3CvmH3UyyPEcKhjzor/UI-samples_SDK-Clients-and-Partners?node-id=5106-9598&node-type=frame&t=tdoyHRNGZxwpFsgf-0)<br/>