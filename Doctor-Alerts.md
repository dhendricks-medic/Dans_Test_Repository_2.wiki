The purpose of this document is to create a list of thresholds which would trigger an alert to be sent to the doctor. This document will grow significantly once we start collecting data and making correlations between previously un-related data and medical diagnostics.

Note, this list is just the musings of Dan Hendricks. Before we code these up, we need to sit down with a doctor and get their input on these alerts.

A similar list is kept in another document for Patient Alerts

### Blood Pressure Alerts.
- High Blood Pressure Threshold. This triggers the first time a patient has 3 blood pressure measurements above the danger threshold in a single week. (This is necessary to avoid any potential). 

- Rapid Changes of Blood Pressure. This triggers if the rate of change in blood pressure exceeds a certain threshold (possibly determined by the absolute value of the time derivative, averaged over several days/weeks?)



