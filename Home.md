Data to be Stored for each flush in Gen 1:
Note, that this list is going to grow, and change often, so be prepared for modifications.

## **User id:** 	(if known)(single data entry)

## **Event Time:**
	Time Start, Time Stop

	Calculated atributes to be saved
		-Total time length
		-Number of times per day

	Probably won't display this to user


## **Seat Sensor Data:**
	Time: 
		- Single column of time data, (2 kHz)
	Ballistocardiogram:	
		- Single column data (2 kHz)
	PPG: 
		- 4 columns of data (2 kHz)

	Calculated Attributes to be saved:
		- Ave Heart Rate  ((PPG and Ballisto), Possible FFT, Peak detection, Statistics)
		- Std Deviation HR (Statistics)
		- irregularity score 
		- Pulse Transit Time (Combine PPG and Ballistocadiogram)
		- Blood Pressure 
			- diastolic
			- Systolic
		- Likely others to be added to this list

	What to display to User: 
		- Ave Heart Rate (Single point, trend)
		- PTT (Point, trend)
		- Blood Pressure (Single point, trend)

## **Volume Measurement:**
	Raw Data = 2 columns of data (time, measurement, 20 Hz)

	Calculated Attribute to be saved:
		- (total volume)
		- (rate)
		- Liquid vs solid (?)
	
	Probably wont display this to user


## **Body Temperature** (Possibly not on Gen 1): 
	- Single data entry

	Calculated Attribute to be saved
		- Cycles (female?)

	What to show to User:
		- Body Temp (Trend )
		- Cycles

## **Weight Scale:**
	Weight Scale-Foot: 	
		- 2 columns data (time, measurement)
	Weight Scale-Seat:
		- 2 columns data (time, measurement)

	Calculated attributes:
		- Total weight (Single entry)
		- Delta weight during event (Single entry)
		- Potential information on weight distribution (Find some metric to quantify things?)

	What to show user:
		- total weight (single point, trend)

## **Spectrometer:**
	- spectrum (at least 1, possibly more)

	Calculated attributes:
		- 6+ different analytes (single values)

	What to show user:
		- trend of several of the analytes


## **EKG:**
	- Time series of data (2 Cols)

	Calcualted attributes:
		-Heart Rate Mean: (single data entry)
		-Heart Rate Variance: (single data entry)

## **Bio z:**
	- Time data

	Calcualted attributes:
		-Total Body Water (needs other info as well): 
		- Heart Rate (ave, variance, irregularity)
		- Others

	What to show user:
		-TBW
		- Heart rate will be taken with sevearl instruments, and best will be shown