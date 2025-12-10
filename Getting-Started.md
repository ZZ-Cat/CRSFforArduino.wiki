As per [this announcement](../discussions/168), CRSF for Arduino can now be downloaded and installed in Arduino IDE's Library Manager and PlatformIO's Registry.

## Arduino IDE Library Manager

Simply search up `CRSFforArduino` in the Library Manager, and it's the first entry you see.
<img width="711" height="319" alt="Screenshot_20251211_095037" src="https://github.com/user-attachments/assets/cf6c3422-192a-490a-ae7e-7af9b7ecaf70" />

Click `INSTALL` and Arduino IDE will automatically download-and-install it for you.  
Then go to `Sketch` ► `Include Library` ► and click `CRSFforArduino` under `Contributed libraries`.

<img width="1274" height="1077" alt="Screenshot_20251211_095326" src="https://github.com/user-attachments/assets/de026c88-b0b6-41dc-8e0c-ae3ffa3575c5" />

That will add _this_ header to the top of your sketch:

```cpp
#include <CRSFforArduino.hpp>
```

## PlatformIO Registry

> [!note]
> Currently, there is a typo in CFA's Registry entry regarding how to include it in your projects.  
> **DO NOT** follow that step, as the information there is incorrect, as it is something carried over from the unofficial version that was uploaded _before_ I could officially publish CRSF for Arduino to the PlatformIO Registry.

Until I fix that crap up, you can follow the instructions I have provided here for the time being.

### Make it a dependency

In your `platformio.ini` file, under your `[env:...]` section, add this to your `lib_deps`:

```
zz-cat/CRSFforArduino@^1.0.4
```

Then build-and-verify your project with:

```bash
pio run -e your_build_environment_here
```

...and that will automatically download and install CFA.

### Include it — the correct way

Use _this_ header to include CRSF for Arduino in your project:

```cpp
#include <CRSFforArduino.hpp>
```

This is the same as you would with the Arduino IDE.

### Via the command line

The instructions for this in the PlatformIO Registry's entry for CFA _is_ correct.  
Although, to save you a click, I shall write it out here too:

```bash
cd path/to/platformio.ini # Switch directory to where you put your platformio.ini file.
pio pkg install --library "zz-cat/CRSFforArduino@^1.0.4"
```

That will automatically download-and-install CFA, and you can use it from there.

---

# Versioning

## Which ones you should use

Currently, there are _two_ separate versions of CRSF for Arduino for Arduino IDE and PlatformIO.  
PlatformIO's version lags behind Arduino IDE's version by a year, as an unknown third party had bet me to the punch regarding publishing CRSF for Arduino to the PlatformIO Registry. Naughty, naughty.  
Anyway, I claimed the namespace and the entry was transferred to me on 2025-12-10 NZDT, and it is now under my name, and this is on my internal "To-do list" to sort out.

For now, this is the hand we're dealt:

- Arduino IDE Library Manager: `v2025.12.8` — 1:1 version parity with the [latest release](../releases/latest)
- PlatformIO Registry: `v1.0.4` — The [last version](../releases/tag/v1.0.4) to have the Point Release model, before I switched to the Rolling Release model.

Ideally, you should use the latest versions wherever reasonably possible, as CFA _is_ under active development by yours truly.

## Rolling Release vs Point Release

From [`v0.1.0`](../tree/v0.1.0) to [`v1.0.4`](../tree/v1.0.4) I used the Point Release model, as it was the only model at the time I was familiar with while I was learning about the Semantic Versioning standard.  
Since learning more about it, I decided to go to a Rolling Release model from [`v2025.9.2`](../tree/v2025.9.2) onwards and keep backward-compatibility with this standard. This means you may get smaller incremental updates instead of one release that has change-logs at least a hundred kilometres long every so often.

I did this to lighten the load, so to speak.  
I found it incredibly time-consuming to remember every little detail on what I did with CFA at the time of release and more often than not, I found I was actually forgetting what I did, and I'd end up leaving out vital changes in my release summaries because of that. Rolling Release means I am able to more easily recall what I actually did with CFA at the time of release, as each change _is_ smaller in quantity. This also brings my release model in alignment with my "Quality not quantity" philosophy, and I am able to focus more on improving the quality of CRSF for Arduino instead of bogging myself down with pushing out the highest quantity of commits/pull requests, ultimately burning myself out in the process.