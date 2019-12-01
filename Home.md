Welcome to the ENGF0001-Challenge-2: Bioreactor control system wiki!
# Dependencies
There are no other dependencies required to use the control system except for the _Energia_, _Code Composer Studio_ and a version of _Python_ **3.6.9** or newer.

***

# Running the UI
The UI is run by running the `controller.py` file but keep in mind that an Energia sketch needs to be currently running on the MSP board for any of its output to be displayed on the UI. No other files need to be accessed.

***

# Using the UI
The control system has to access levels: **GUEST** and **ADMIN**.
* The **GUEST** is able to view graphs representing the current state of the bioreactor and is able to shutdown operation altogether in emergency situations.

* The **ADMIN** can perform all actions a **GUEST** can but has an additional privilege: they have the option to alter the operation of the bioreactor in a separate menu, allowing them to adjust the pH, stirring speed and temperature.

***
