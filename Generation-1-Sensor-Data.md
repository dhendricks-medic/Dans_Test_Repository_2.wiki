Note, While every attempt has been made to ensure that this information is accurate, much of it is still transient.  
The raw data from each sensor will be solidified soon, but the algorithms and attributes calculated and saved by the server will continually change throughout the project as we find new metrics which we need to track.

## User ID:	
	Raw Data: 
		- Single data entry (known or marked as "user unknown")

## Event Times:
	Raw Data:
		- Time Start (Epoch time)
		- Total Time (seconds)

	Attributes Calculated (and Saved) by Server:
		- Number of bathroom visits per day

## Seat Sensor Data (PPG and Ballistocardiogram):
	Raw Data Time: 
		- Single column of time data, (2 kHz) (Possibility of storing a start time, and sample rate, if we can get a consistently consistent measurement time step.
		- Size will be dependent upon length of user session
	Raw Data Ballistocardiogram:
		- Single column data (2 kHz sample rate, 24 bit ADC)
		- Size will be dependent upon length of user session
	Raw Data PPG:
		- 4 columns of data (2 kHz sample rate, , 24 bit ADC)
		- Size will be dependent upon length of user session

	Attributes Calculated (and Saved) by Server:
		- Ave Heart Rate  ((PPG and Ballisto), Possible FFT, Peak detection, Statistics)
		- Std Deviation HR (Statistics)
		- irregularity score 
		- Pulse Transit Time (Combine PPG and Ballistocadiogram)
		- Blood Pressure 
			- Systolic
		- Minimum PTT during urination
		- Minimum PT during defecation
		- Likely others to be added to this list

## Spectrometer:
	Raw Data: 
		- Spectrum (at least 2, possibly more)
			- 2 columns of data, each 175 samples long, for a total of 7 kb of data 

	Attributes Calculated (and Saved) by Server
		- 6+ different analytes (single values)

## Refractometer:
	Raw Data: 
		- Index of refraction (Single value)

## Hand-held Unit (Remote): 
	Raw Data: 
		- EKG: Time series of data (2 Cols)
		- PPG: Time series of data (2 Cols)

	Attributes Calculated (and Saved) by Server
		-Heart Rate Mean: (single data entry)
		-Heart Rate Variance: (single data entry)

## Foot Scale (Bio z, weight):
	Raw Data Bio Z: (will be dependent upon length of user session)
		- 2 columns time data (1 kHz sample rate) (possibly just a single number if we get heart beat elsewhere)
	Raw Data Weight: (will be dependent upon length of user session)
		- Weight (time, measurement, same sample rate as ballisto)

	Attributes Calculated (and Saved) by Server
		- Heart Rate (ave, variance, irregularity)
		- Diastolic Blood Pressure (?)
		- Others

	What to show user:
		-TBW

## Volume Measurement:
	Raw Data: 
		- 2 columns of data (time, measurement, 20 Hz)

	Attributes Calculated (and Saved) by Server
		- (total volume)
		- (rate)
		- Liquid vs solid (?)

## Body Temperature (Possibly not on Gen 1): 
	Raw Data: 
		- Time Data 

	Attributes Calculated (and Saved) by Server
		- Cycles (female?)

	What to show to User:
		- Body Temp (Trend )
		- Cycles

## Attributes Calculated by Combining Sensors:

    - Heart Rate (Will be calculated by many sensors, and algorithm will predict which one is most accurate, and display that one to the user)
    - Total weight (will need to combine foot scale with weight scale on seat (ballisto))
    - Weight delta (will combine foot scale with seat scale)
    - Weight distribution/patterns (Foot scale+seat scale, possibly used for identification)
    - Total Body Water(TBW). combine Bio-Z with user data (height, weight, age)

## What to Show User:

Note: We will show the user enough data to get them interested in their own health, and encourage them to meet health goals, but we will not be showing the user any medical diagnostics. All medical diagnostics will need to go through a doctor, who will verify the data and diagnosis, decide what action to take and how to inform the user.

- Weight (trend)
- Heart Rate (trend)
- PTT (trend)
- Blood Pressure (trend)
- Glucose (trend)
- Maybe a few other analytes (urea, Creatinine)
- Temperature cycle (female)
