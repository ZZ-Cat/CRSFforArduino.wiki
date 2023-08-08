## Overview

By design, the API is meant to be simplistic & easy to integrate into your existing sketches/projects.  
Code examples are provided as 'pseudo-code' to help convey the context of a particular function.

## The API

### Constructors & instantiation

⚠️ **ATTENTION:** You MUST NOT use _any_ of CRSF for Arduino's API functions before instantiation.  
You MUST create an instance of CRSF for Arduino _before_ you can use its API.

#### Constructors

- `CRSFforArduino()`

This is the default constructor. It creates an instance of CRSF for Arduino.

Default settings are as follows:

- Baud rate: 420 KB/s
- UART Rx pin: 0
- UART Tx pin: 1

The settings above means internally, `Serial1` from the Arduino API is used to provide communications to & from your TBS Crossfire or ExpressLRS receiver.

- `CRSFforArduino(uint8_t RxPin, TxPin)`

This constructor is currently a work-in-progress & it is _not_ recommended to use in your projects for the time being.  
When this constructor is properly fleshed out, you will be able to choose your own location for the UART Rx & Tx pins.

**NB:** These pin locations _are_ subject to the limitations on specific locations of a particular chip-set's hardware UART ports & pin assignments.

#### Instantiation

There are two ways you can create an instance of CRSF for Arduino:
1. Declare CRSF for Arduino as a global object.
   - Benefits:
     - Straightforward.
   - Drawbacks:
     - Creates both memory & hardware leaks.
     - CRSF for Arduino is globally initialised, which can impact other resources in a generously sized sketch where you need to juggle resources with other libraries.
2. Declare a pointer to CRSF for Arduino.
   - Benefits:
     - You create a new instance of CRSF for Arduino when the rest of your sketch actually _needs_ it.
     - You have deterministic error handling for when no memory is allocated.
     - As a defensive programming measure, you can guard code execution from trying to initialise CRSF for Arduino, when no memory was allocated.
     - You have far greater control over when the necessary resources for CRSF for Arduino are allocated & deallocated.
   - Drawbacks:
     - Slightly more complex.
     - To avoid memory & hardware leaks, you need to ensure that the object is deleted when your sketch is finished using CRSF for Arduino.
       This is fairly easy to do by using the `delete` operator.

Object declaration looks like this...

```cpp
#include "CRSFforArduino.h"

/* Declare CRSF for Arduino as a global object. */
CRSFforArduino crsf = CRSFforArduino();

void setup()
{
    /* Your set-up code here... */
}

void loop()
{
    /* Your main code here... */
}
```

Using a pointer to CRSF for Arduino looks like this...

```cpp
#include "CRSFforArduino.h"

/* Declare a pointer to CRSF for Arduino. */
CRSFforArduino *crsf;

void setup()
{
    /* You can create an instance of CRSF for Arduino when your sketch actually needs it. */
    crsf = new CRSFforArduino();

    /* You can check if the memory was actually allocated. */
    if (crsf != NULL)
    {
        /* Here is where you can initialise CRSF for Arduino. */
    }

    /* If no memory was allocated to CRSF for Arduino, here is where you can handle the error. */
    else
    {
        // Stop here, for now.
        while (true)
        {
            ;
        }
    }

    /* Your set-up code here... */
}

void loop()
{
    /* Your main code here.
    For the purposes of this example, loop() will execute for three times before deleting CRSF for Arduino. */
    for (int i = 0; i < 3; i++)
    {
        // Do nothing. This is only here to convey the context of what to do when your sketch is finished with CRSF for Arduino.
    }

    /* At some point, your hardware is finished using CRSF for Arduino.
    Therefore, you must free the resources that were previously allocated to prevent memory & hardware leaks.
    Pro Tip: As a defensive programming measure, check that CRSF for Arduino was already allocated. */
    if (crsf != NULL)
    {
        // This is how you free the resources that were allocated.
        delete crsf;

        /* NB: You MUST NOT use any of CRSF for Arduino's API functions.
        If you need to use the API again, you MUST create a new instance (see above) of CRSF for Arduino before any of its API functions.
    }

    /* Stop here, because the example above has finished executing & no further action is needed. */
    while (true)
    {
        ;
    }
}
```