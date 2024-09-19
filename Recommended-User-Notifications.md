### ETA of first metrics has passed
[Android notification](https://www.figma.com/design/AdTt3CvmH3UyyPEcKhjzor/UI-samples_SDK-Clients-and-Partners?node-id=5003-3432&t=9zsP6hjCFYUHEFlx-0)<br>
[iOS notification](https://www.figma.com/design/AdTt3CvmH3UyyPEcKhjzor/UI-samples_SDK-Clients-and-Partners?node-id=5003-3464&t=9zsP6hjCFYUHEFlx-0)
#### Why can the metric arrival time be delayed?
Sometimes cog. fitness and sleep metrics need a little bit more time in case there is not enough data generated or if the person has a very irregular sleep pattern to begin with.<br>
#### ETAs for the metrics
Social (Writing) Engagement: 2 days<br>
Cognitive Fitness: 4 days<br>
Sleep: 7 days<br>
Behavioral age: 21 days<br>

---

### Too low phone/keyboard usage to compute scores
After day 1 of implementation, <100 taps per day are considered as too low phone/keyboard usage to compute scores.<br>
[Android notification](https://www.figma.com/design/AdTt3CvmH3UyyPEcKhjzor/UI-samples_SDK-Clients-and-Partners?node-id=5003-3434&t=9zsP6hjCFYUHEFlx-0)<br>
[iOS notification](https://www.figma.com/design/AdTt3CvmH3UyyPEcKhjzor/UI-samples_SDK-Clients-and-Partners?node-id=5003-3462&t=9zsP6hjCFYUHEFlx-0)


#### How much does the users need to use their phone for the service to work?
Regular phone usage is sufficient to pick up the data to run our analysis. In fact, we encourage limited screen time as part of a healthy and balanced lifestyle.

#### Why are no scores delivered on certain days?
For each score, we provide a range that indicates how accurate our score estimate is (Confidence Interval). This typically depends on the intensity of the user’s phone use. For certain phone/keyboard usage patterns, we don’t get enough data to make a reasonably accurate calculation. On such days, we don’t provide a score. The score will be computed once the users start using their phone/keyboard regularly again.

---

### Other conditions that do not allow scores to be calculated
[Android notification: Missing permission(s)](https://www.figma.com/design/AdTt3CvmH3UyyPEcKhjzor/UI-samples_SDK-Clients-and-Partners?node-id=5003-3474&t=9zsP6hjCFYUHEFlx-0)<br>
[Android & iOS notification: Paused data collection](https://www.figma.com/design/AdTt3CvmH3UyyPEcKhjzor/UI-samples_SDK-Clients-and-Partners?node-id=5003-3476&t=9zsP6hjCFYUHEFlx-0)<br>

---

### Battery Optimization on Android
[See our Wiki for Android-specific questions](https://github.com/QuantActions/quantactions-android-sdk/wiki/Battery-Optimization)

