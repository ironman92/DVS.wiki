# DVS
## Data Validation Script

The purpose of DVS is to provide a unified platform for validating data, cross platform. For example, have a web browser validate a form pre-submit, then have the server run the same validation before saving data. This logic provides a clean interface in the browser while forcing clean data on the server while only needing to maintain one validation script.

An example script might look like:

	NOT EMPTY username
	ERROR
		'Password must be 10+ characters and must contain at least one of each: lowercase, uppercase, number'
		MATCH '^((?=.*[A-Z])(?=.*[a-z])(?=.*[0-9]).{10,})$' new_password
	ERROR
		'Passwords must match'
		== new_password cfm_password
	ALL (SET) (gender enable)
	MATCH '^.+ .+$' full_name

The engine uses a command stack, popping and process arguments during execution. In the above example, the first command the engine would see is NOT. This NOT command requires one argument, so the engine pops and evaluates the next command. This is EMPTY, which also requires one argument. The engine again pops and evaluates the next command. This is "username". This, since it is not a command, is assumed to be an array index. The value stored at array[username] will be returned. EMPTY then evaluates weather this is empty or not, and returns that value. NOT then inverts this, and returns. The main engine then tests validity.

See the [Command Listing](Command-Listing)