# Data Validation Script

The purpose of DVS is to provide a unified platform for validating data, cross platform. For example, have a web browser validate a form pre-submit, then have the server run the same validation before saving data. This logic provides a clean interface in the browser while forcing clean data on the server while only needing to maintain one validation script.

An example script might look like:

	ALL (NOT EMPTY) (Scouters_Name Match_Number Team_Number)
	SET Elevated
	OR	EMPTY Additional_People_1_Lv1
		ANY (NOT EMPTY) (Climb_Level_1 Climb_Level_2 Climb_Level_3)
	OR	EMPTY Climb_Level_1
		NOT EMPTY Time_Level_1
	OR	EMPTY Climb_Level_2
		NOT EMPTY Time_Level_2
	OR	EMPTY Climb_Level_3
		NOT EMPTY Time_Level_3

See the [Command Listing](Command-Listing)