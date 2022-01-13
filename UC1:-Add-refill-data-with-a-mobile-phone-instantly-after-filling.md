## Actor

Driver

## Preconditions

*   Some fuel has entered the vehicles fuel tank
    
*   The vehicle is registered to the service
    
*   The user has an account in the service
    

## Triggers

*   Some fuel has entered the vehicles fuel tank and the driver want’s to log that fill-up.
    

## Main Success Scenario

### Description

After filling the car’s fuel tank up the driver adds fill-up information to the service with a mobile phone while still sitting at the gas station.

### Steps

1.  The driver opens a mobile phone and navigates to the fill-up site
    
2.  The driver logs in with valid credentials
    
3.  The driver selects a proper vehicle
    
4.  The driver enters the information at hand:
    
    1.  Total odometer, fuel price per litre, total filled amount, information that the tank got full
        
5.  The driver sees the entered data with calculated fuel consumption to be sure that the data was entered correctly.
    

### Termination outcome

Fill-up data is properly entered and stored.

## Alternative Paths

### The driver has only one vehicle

Step 3 of main success scenario is omitted automatically.

### The tank was not filled-up completely

Steps 4 and 5 change as follows:

1.  Stays the same…
    
2.  Stays the same…
    
3.  Stays the same…
    
4.  The driver enters the information at hand:
    
    1.  Total odometer, fuel price per litre, total filled amount, information that the tank did not get full
        
5.  The driver sees the entered data with a message to inform that since the tank did not get full, the fuel consumption for this fill-up can’t be calculated. The next calculation occurs next time the tank is filled fully.