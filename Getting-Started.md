This guide will walk you through downloading CRSF for Arduino and adding it to your local Arduino libraries.

For PlatformIO users, the process is simpler and more straightforward.  
For Arduino IDE users, the process is a bit more "hands-on".

In either case, both methods assume you have a basic knowledge of the development environment you are working with, and have installed the required development board support packages for your chosen target. Keep in mind that the majority of STM32 targets are _only_ available via stm32duino, which is _not_ available to PlatformIO.

## Versioning — which one should I use?

Even though CRSF for Arduino uses the Rolling Release model instead of Point Release, its versioning is backward-compatible with traditional Point Release Semantic Versioning. This is so it can be seen by both the Arduino IDE and PlatformIO as the `library.properties` and `library.json` files expect Semantic Versioning.

You SHOULD use the latest release unless you have a valid reason to have CFA's version pinned to something older.  
Keep in mind that if you are still using v1.0.4 or older, these used the Point Release Model and I have since discontinued support for them.

## Arduino IDE Users

> [!NOTE]
> CRSF for Arduino is _not yet_ supported in the Arduino Library Manager.  
> At this time, you are `REQUIRED` to install it _manually._

1. In my [Releases](../releases/latest) section, Download the `Source Code (ZIP)` in the `Assets` section, and save to a convenient space on your hard drive.
2. In the Arduino IDE, go to `Sketch` -> `Include Library` -> `Add .ZIP Library...`
3. Click `CRSFforArduino-2025.10.26` and Arduino IDE will automatically install it for you.
4. Build-test one of the examples. preferably the `rc_channels` example by `File` -> `Examples` -> `CRSFforArduino` -> `rc_channels`.
5. Click `Verify` and the build should pass.

If you see an error flag what tells you that the library already exists (EG you're updating from an older version), delete the version of CRSF for Arduino that is currently there, then follow the above steps from 2 onwards.

## PlatformIO Users

> [!NOTE]
> CRSF for Arduino is _not yet available_ in the PlatformIO Registry.

There are a few ways to install CRSF for Arduino in your project with PlatformIO.  
The most straightforward method is the method described in the [Library Dependency](#Library-Dependency) section.  
The second method is through the [Command Line](#Via-the-Command-Line).

In either case, you are `REQUIRED` to pay close attention to the Semantic Version tag. IE the hash tag representing the specified version of CRSF for Arduino you want to use.  
A valid version tag looks like this: `#vMAJOR.MINOR.PATCH`.  
Where, `MAJOR` is a representation of the Major release, `MINOR` is a representation of the Minor release, and `PATCH` is a representation of releases containing bug fixes.  
EG: `#v2025.10.26` represents the 2025-10-26 release of CRSF for Arduino.

### Library Dependency

Simply copy the following link to your `lib_deps` section of your `platformio.ini` file:

```shell
https://github.com/ZZ-Cat/CRSFforArduino.git#MAJOR.MINOR.PATCH
```
Simply replace the `MAJOR.MINOR.PATCH` with the desired Version of CRSF for Arduino you want to use.

### Via the Command Line

#### First time

If this is your first time installing CRSF for Arduino, you only need to type one command into your terminal and hit enter:

```shell
pio pkg install -l https://github.com/ZZ-Cat/CRSFforArduino.git#MAJOR.MINOR.PATCH
```

Simply replace the `MAJOR.MINOR.PATCH` with the desired Version of CRSF for Arduino you want to use.

#### Updating an older version

This method is a little bit more involved, because you are currently `REQUIRED` to "manually" delete your existing version of CRSF for Arduino.  
First off, delete your existing version with:

```shell
pio pkg uninstall -l https://github.com/ZZ-Cat/CRSFforArduino.git#MAJOR.MINOR.PATCH
```

In this case, `MAJOR`, `MINOR,` and `PATCH` represent your _current_ version of CRSF for Arduino.  
If you're unsure of what version you have, you can view CRSF for Arduino's boiler plate by defining and setting `CRSF_DEBUG_ENABLED` to `1` in `CFA_Config.hpp`, then run your sketch as normal...

```cpp
#include "Arduino.h"
#include "CRSFforArduino.hpp"

CRSFforArduino *crsf = nullptr;

void setup()
{
    // Wait for Serial Monitor to open.
    while (!Serial)
    {
        delay(100);
    }

    /* ... */

    // Initialise CRSF for Arduino.
    crsf = new CRSFforArduino();
    if (!crsf->begin())
    {
        delete crsf;
        crsf = nullptr;

        Serial.println("CRSF for Arduino could not initialise.");
        Serial.flush();
    }

   /* ... */
}

void loop()
{
   /* ... */
}
```

Next up, install the [latest](../releases/latest) version with the following command:

```shell
pio pkg install -l https://github.com/ZZ-Cat/CRSFforArduino.git#MAJOR.MINOR.PATCH
```

In this case, `MAJOR.MINOR.PATCH` represents the latest version number of CRSF for Arduino. EG `#v2025.10.26` represents the 2025-10-26 release.