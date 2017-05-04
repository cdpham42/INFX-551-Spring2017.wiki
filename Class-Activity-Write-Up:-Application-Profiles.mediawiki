
Our stakeholders will consist of individuals who are likely unfamiliar with the intricacies of meteorological data. These individuals will be community leaders and politicians, who will desire to use the provided data to inform their decisions regarding potential legislation.

While the existing schema known as NetCDF is able to convey all necessary information regarding our project, dealing with any data following this schema has a steep learning curve, requiring both an understanding of programming and meteorological sciences. Thus our curation protocol will attempt to translate elements of the NetCDF format into a schema that can be easily imported into Excel, a program our stakeholders will be familiar with. The end goal of our project is to deliver our stakeholders two files. The first will be a comma delimited file containing axis information (latitude, longitude, altitude and time) and physical quantities (pressure, temperature.) The second will be the original NetCDF file to account for stakeholders who might have experience regarding meteorological data.

Our efforts to curate elements of the NetCDF schema will allow for our new dataset to be easily encoded in a Json format, although our ultimate goal is to convert said data into a comma delimited format. While creating new schemas exudes a lot of responsibility on the creator for maintaining its upkeep, our team believes that simplifying the already established NetCDF format will result in easily readable datasets without the added work of maintaining a new schema. Our schema will attempt to maintain its simplicity by having minimal rules, requiring only proper data units in the case of measurements, such as Celsius over Fahrenheit.

Meteorological Data by Area:
	Description:
		Abstract: 
			Format: String
			Required: No
			Example: “This data represents...”
		Purpose:
			Format: String
			Required: No
			Example: “This data could be used for...”
	Axis Information:
		Latitude:
			Format: Float
			Required: Yes
			Example: 47.608013
		Longitude:
			Format: Float
			Required: Yes
			Example: -122.335167
		Altitude (ft):
			Format: Float
			Required: Yes
			Example: 518 
		Time:
			Format: DateTime (mm/dd/yyyy hh:mm:ss)
			Required: Yes
			Example: 06/17/2016 15:02:50
	Physical Quantities:
		Pressure (in):
			Format: Float
			Required: Yes
			Example: 30.05
		Temperature (Celcius):
			Format: Float
			Require: Yes
			Example: 15

