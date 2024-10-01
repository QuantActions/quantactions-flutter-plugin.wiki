## Estimated Time of Arrival (ETA)

Each metric has a different ETA, its value in days can be retrieved from the SDK (e.g. Metric.cognitiveFitness.eta)

Note that our algorithms are completely data driven, hence the ETA is just a static indication and might not reflect the effective ETA for a particular user, i.e. for some users some metrics might be ready before or after the defined ETA.

Delay in some metrics might be due to not enough data being collected. If the delay persists for more than 2-3 days pass the ETA we recommend checking that the app is correctly setup, i.e. in Android all permissions and given and the background process is running and in iOS the user is using the keyboard in all their apps.

The SDK does not provide a way to request to the QuantActions API how much data is still needed or how many days are left before a metric is ready. For this reason we handle these cases in the UI by using logic on the static ETA.

See [notifications](https://github.com/QuantActions/quantactions-flutter-plugin/wiki/Recommended-User-Notifications) for more in depth suggestions on what to do in case ETA for a metrics has passed.

## Descriptions


### Sleep

[English](https://strapi.qavm2.quantactions.com/metrics?name=sleep&_locale=en) - 
[Deutsch](https://strapi.qavm2.quantactions.com/metrics?name=sleep&_locale=de)

#### Why can it be useful to track sleep quality?
Measuring sleep quality can help identify underlying factors that affect a person’s sleep. It can also be useful in identifying sleep patterns (good or bad) over a period and highlighting potential sleep issues that may be present.<br>
In addition, it can be used to track progress over time in improving sleep habits and overall quality of sleep.

---

### Sleep duration<br>
[English](https://strapi.qavm2.quantactions.com/metrics?name=sleep_summary&_locale=en) - 
[Deutsch](https://strapi.qavm2.quantactions.com/metrics?name=sleep_summary&_locale=de)

---

### Cognitive Fitness<br>
[English](https://strapi.qavm2.quantactions.com/metrics?name=cognitive&_locale=en) - 
[Deutsch](https://strapi.qavm2.quantactions.com/metrics?name=cognitive&_locale=de)

#### Why can it be useful to measure cognitive fitness?<br>
Cognitive impairments go hand in hand with many mental health problems such as chronic stress, fatigue or burnout. Chronic stress, for example, often negatively affects key cognitive functions such as memory, reaction times, attention span, and concentration skills. It is also likely that high stress levels lead to fluctuations in cognitive performance.<br> 
Detection of subtle changes in cognitive performance serves as an objective feedback tool and can support in early detection of conditions that affect cognitive performance.<br> 
In addition, daily habit formation also begins with awareness of factors that influence each other. Objective feedback helps to understand which behaviors (e.g. physical exercises, yoga courses, etc.) are likely to have positive effects and which are not, so that appropriate adjustments can be made.

---

### Action time<br>
[English](https://strapi.qavm2.quantactions.com/metrics?name=action&_locale=en) - 
[Deutsch](https://strapi.qavm2.quantactions.com/metrics?name=action&_locale=de)

---

### Behavioural Age<br>
[English](https://strapi.qavm2.quantactions.com/metrics?name=age&_locale=en) - 
[Deutsch](https://strapi.qavm2.quantactions.com/metrics?name=age&_locale=de)

---

### Social Engagement (Android)<br>
[English](https://strapi.qavm2.quantactions.com/metrics?name=social&_locale=en) - 
[Deutsch](https://strapi.qavm2.quantactions.com/metrics?name=social&_locale=de)

---

### Social Writing Engagement (iOS)<br>
[English](https://strapi.qavm2.quantactions.com/metrics?name=social_iOS&_locale=en) - 
[Deutsch](https://strapi.qavm2.quantactions.com/metrics?name=social_iOS&_locale=de)

---

### Screen Time (Android)<br>
[English](https://strapi.qavm2.quantactions.com/metrics?name=screen_time_aggregate&_locale=en) - 
[Deutsch](https://strapi.qavm2.quantactions.com/metrics?name=screen_time_aggregate&_locale=de)

---

### Screen Time (iOS)<br>
[English](https://strapi.qavm2.quantactions.com/metrics?name=screen_time_aggregate_iOS&_locale=en) - 
[Deutsch](https://strapi.qavm2.quantactions.com/metrics?name=screen_time_aggregate_iOS&_locale=de)

