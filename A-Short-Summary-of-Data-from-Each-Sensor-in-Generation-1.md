Note, While every attempt has been made to ensure that this information is accurate, much of it is still transient.  
The raw data from each sensor will be solidified soon, but the algorithms and attributes calculated and saved by the server will continually change throughout the project as we find new metrics which we need to track.

## **User id:** 	
         Raw Data: 
		- single data entry (known or marked as "user unknown")

## **Event Times:**
	Raw Data:
		- Time Start, Total Time

	Attributes Calculated (and Saved) by Server:
		- Number of bathroom visits per day

## **Seat Sensor Data (PPG and Ballistocardiogram):**
	Raw Data Time: 
		- Single column of time data, (2 kHz) (Possibility of storing a start time, and sample rate, if we can get a consistently consistent sample time step.
	Raw Data Ballistocardiogram:	
		- Single column data (2 kHz)
	Raw Data PPG: 
		- 4 columns of data (2 kHz)

	Attributes Calculated (and Saved) by Server:
		- Ave Heart Rate  ((PPG and Ballisto), Possible FFT, Peak detection, Statistics)
		- Std Deviation HR (Statistics)
		- irregularity score 
		- Pulse Transit Time (Combine PPG and Ballistocadiogram)
		- Blood Pressure 
			- diastolic (maybe?)
			- Systolic
		- Minimum PTT uring urination
		- Minimum PT during defacation
		- Likely others to be added to this list

	What to display to User: 
		- Ave Heart Rate (Single point, trend)
		- PTT (Point, trend)
		- Blood Pressure (Single point, trend)

## **Volume Measurement:**
	Raw Data: 
		- 2 columns of data (time, measurement, 20 Hz)

	Attributes Calculated (and Saved) by Server
		- (total volume)
		- (rate)
		- Liquid vs solid (?)
	
## **Body Temperature** (Possibly not on Gen 1): 
	Raw Data: 
		- Time Data 

	Attributes Calculated (and Saved) by Server
		- Cycles (female?)

	What to show to User:
		- Body Temp (Trend )
		- Cycles

## **Weight Scale:**
	Raw Data Weight Scale-Foot: 	
		- 2 columns data (time, measurement)
	Raw Data Weight Scale-Seat:
		- 2 columns data (time, measurement)

	Attributes Calculated (and Saved) by Server
		- Total weight (Single entry)
		- Delta weight during event (Single entry)
		- Potential information on weight distribution (Find some metric to quantify things?)

	What to show user:
		- total weight (single point, trend)

## **Spectrometer:**
	Raw Data: 
		- Spectrum (at least 2, possibly more)

	Attributes Calculated (and Saved) by Server
		- 6+ different analytes (single values)

	What to show user:
		- trend of several of the analytes

## **Refractometer:**
	Raw Data: 
		- Index of refraction (Single value)

## **EKG:** (From 
	Raw Data: Time series of data (2 Cols)

	Attributes Calculated (and Saved) by Server
		-Heart Rate Mean: (single data entry)
		-Heart Rate Variance: (single data entry)

## **Bio z:**
	Raw Data: 
		- 2 columns time data (1 kHz)

	Attributes Calculated (and Saved) by Server
		-Total Body Water (needs other info as well): 
		- Heart Rate (ave, variance, irregularity)
		- Diastolic Blood Pressure (?)
		- Others

	What to show user:
		-TBW
		- Heart rate will be taken with sevearl instruments, and best will be shown
## ** Attributes Calculated by Combining Sensors:**

bob

'>'bobette
