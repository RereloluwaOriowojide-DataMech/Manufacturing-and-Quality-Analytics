#BACKGROUND
A tier 2 automotive parts manufacturer producing machined aluminum housing and steel shafts across two assembly/machining lines (Line A and Line B) operating over 8 hour shifts (Morning, Afternoon,Night)

#PROBLEM STATEMENT
Over the last quarter, plant management noted that "Line B's" Overall scrap rate Jumped froma baseline of 1.8% to 4.6%, costing roughly $14500 per month on wasted billet materilas and machine hours. Standard daily shift reports only show total parts produced per day, hiding which specific machine, Operator, shift, or product SKU is driving the dimensional defects.

#MISSION
The objectives of this project is to isolate the hidden operatinal anomalies and present an actionable root cause report.

#DATASET
A cleaned-up version of the factory data set, separated into DIMENSIONS TABLES and a quantitative FACT TABLE is uploaded for reference. A star schema model was used to connect the data for easy analysis. The DIMENSIONS made up the Input and the input Components of the SIPOC diagram, while the FACTS made up the Output components

#DIMENSIONS_PRODUCT TYPE
The dimensions table consisting of the part name, Material(Aluminum-6061 and Steel 4140),SKU code, Standard Cycle, Unit Scrap Cost/USD and the Product ID

#DIMENSIONS_WORKERS
Consist of 9 Operators with their skill level, tenure months and Workers ID

#DIMENSIONS_DATE
Contains the Date key, Date ID for fact connection, and the dataset resampled into weekly results for easy analysis. It is the 14 weeks datetime label

#DIMENSIONS_SHIFT AND DEFECT
A cleaned-up dimension table obtained from the fact table. It shows an indexed unique defect code and shift combination

#DIMENSIONS_PRODUCTION LINE
Describes Line A and B. It shows the line name, supervisor name and a target OEE of 0.85

#DIMENSIONS_Machine
This table shows the Machines installation year, brand, Machine name, their assigned production line and factory given machine ID

#FACTS_PRODUCTION
This is the quantitative dataset that contains all IDs relating to all the DIMENSIONS and measured OUTPUTS. A high level of concentration is placed on the Scrap Quantity, downtime minute and a programmed Scrap cost aggregation
