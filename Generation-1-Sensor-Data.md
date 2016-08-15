This document summarizes what data will be passed to the database by the toilet in a standard bathroom experience. Additionally, some of the initial calculations run by the server are listed. This is a preliminary list, and the actual number of calculations run by the server will likely grow.

Note, While every attempt has been made to ensure that this information is accurate, much of it is still transient.  

The raw data from each sensor will be solidified soon, but the algorithms and attributes calculated (and saved) by the server will continually change throughout the project as we find new metrics which are important to a user's health.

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
		- Single column of time data, (2 kHz) 
		- Possibility of storing a start time, and sample rate (to be determined).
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
	Raw Data EKG: 
		-Time series of data (2 Cols) (sample rate ?, ADC ?)
	Raw Data PPG: 
		-Time series of data (2 Cols) (sample rate ?, ADC ?)

	Attributes Calculated (and Saved) by Server
		-Heart Rate Mean: (single data entry)
		-Heart Rate Variance: (single data entry)

## Foot Scale (Bio z, weight):
	Raw Data Bio Z:
		- 3 columns time data (time, complex impedance, 1 kHz sample rate) (ADC?)
		- Possibly just a single number if we get heart beat elsewhere
		- Will be dependent upon length of user session
	Raw Data Weight:
		- Weight (time, measurement, same sample rate as ballisto)
		- Will be dependent upon length of user session

	Attributes Calculated (and Saved) by Server
		- Heart Rate (ave, variance, irregularity)
		- Diastolic Blood Pressure (?)
		- Others

## Volume Measurement: (Capacitive sensor)
	Note, this sensor is still in transience. The information below is for the capacitive sensor, which may not be the final sensor.

	Raw Data: 
		- 2 columns of data (time, measurement, 20 Hz, 16 bit ADC)

	Attributes Calculated (and Saved) by Server
		- (total volume)
		- (rate)
		- Liquid vs solid (?)

## Gas Sensor Measurement:
	Raw Data: 
		- 2 columns of time data (time, resistance)

	Attributes Calculated (and Saved) by Server
		- High VOC events

## Body Temperature (Possibly not on Gen 1): 
	Raw Data: 
		- 2 columns of time data (time, voltage) (rate 10 Hz, ADC?)

	Attributes Calculated (and Saved) by Server
		- Cycles (female?)


## Attributes Calculated by Combining Sensors:

    - Heart Rate (Will be calculated by many sensors, and algorithm will predict which one is most accurate)
    - Total weight (will need to combine foot scale with weight scale on seat (ballisto))
    - Weight delta (will combine foot scale with seat scale)
    - Weight distribution/patterns (Foot scale+seat scale, possibly used for identification)
    - Total Body Water(TBW). combine Bio-Z with user data (height, weight, age)
    - Bowel Movement, (time, mass) (combine VOC and weight scales)

## What to Show User:

Note: We will show the user enough data to get them interested in their own health, and encourage them to meet health goals, but we will not be showing the user any medical diagnostics. All medical diagnostics will need to go through a doctor, who will verify the data and diagnosis, decide what action to take and how to inform the user.

- Weight (trend)
- Heart Rate (trend)
- PTT (trend)
- Blood Pressure (trend)
- Glucose (trend)
- Maybe a few other analytes (urea, Creatinine)
- Temperature cycle (female)
