The purpose of this document is to create a list of thresholds which would trigger an alert to be sent to the doctor. This document will grow significantly once we start collecting data and making correlations between previously un-related data and medical diagnostics.

A similar list is kept in another document for Patient Alerts

Note, this list is just the musings of Dan Hendricks. Before we code these up, we need to sit down with a doctor and get their input on these alerts. I'm not a doctor, I don't actually know what is important and what is not.

Eventually I hope to include code snipits which implement each of the algorithms. 

### Blood Pressure Alerts.
- Blood Pressure Thresholds. This triggers if the average blood pressure over the course of a week (?) measures above (or below) a preset threshold, and the standard deviation of those measurements is within reasonable bounds (This is needed to prevent a single really bad measurement from skewing the data). After the first time, a doctor is notified every 6 months if the blood pressure continues to stay above the threshold. Possibility of having the doctor set the threshold for each patient. There will probably be several thresholds, each with a separate level of severity. Thresholds could be dependent upon individual needs, or by age, height, weight.... etc. These thresholds will likely be chosen by machine learning once we have enough data at Medic.

- Rapid Changes of Blood Pressure. This triggers if the rate of change in blood pressure exceeds a certain threshold (possibly determined by the absolute value of the time derivative, averaged over several days/weeks?). 

- Single High Blood Pressure Threshold. This may not trigger the doctor immediately, but it might trigger the server to run a few comparisons between blood pressure and PTT and determine if the high blood pressure was a fluke or if it could be indicative of a blood clot.  

### Heart Monitors.
- High Heart Rate Threshold. This triggers the first time a patient has an average heart rate above a certain threshold for a week (?) and the standard deviation of the measurements is within reasonable bounds. After the first time, the doctor is notified every 6 months if the rate stays above the threshold. Thresholding done by doctor, and by machine learning once we get enough data. 

- Irregular Heart Beat. Triggers the first time a patient's heart rate is determined to be irregular. 

### Weight / Body Fat
- Thresholding (see other thresholds).

- Rapid Weight Change

### Glucose

- Thresholding (High, Low, average, standard deviation etc.)

- rapid changes

### Temperature

- Single measurement Threshold. Not the average, because we want to treat someone with a fever right away. This means we need the temperature measurement to be more dependable than the other measurements. 

- If female, notify of changes in temperature cycle 