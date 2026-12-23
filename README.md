# Arduino Library "DigitalInputWithDelay"

## Source
This library is available at [Github repository][Github_DigitalInputWithDelay] and [PlatformIO registry][PlatformIO_DigitalInputWithDelay].

## Description
DigitalInputWithDelay is a C++ library for Arduino that provides a single class of the same name.\
It reads a digital input and delays its state changes by configurable durations, with independent delay times for ON and OFF transitions. This is useful for debouncing mechanical switches and filtering unstable signal transitions. The configuration of the MCU pin is done in the constructor of the class.

## Usage
Create an object of this class to use it.
The constructor arguments are:

- `uint8_t i_DI`: The number of the pin that will be configured as digital input.
- `bool i_UseInternalPullup`: This flag specifies whether the internal pullup of the digital input will be activated or deactivated.
- `bool i_LowActive`: This flag specifies whether the read input state is inverted before evaluating it.
- `uint16_t i_DelayForOn_Milliseconds`: The duration in milliseconds of the delay applied to an ON transition.
- `uint16_t i_DelayForOff_Milliseconds`: The duration in milliseconds of the delay applied to an OFF transition.

Example:
```c++
DigitalInputWithDelay input = DigitalInputWithDelay (1, true, false, 20, 10);
//  1: The pin #1 will be configured as digital input.
//  true: internal pullup will be activated.
//  false: no inversion.
//  20: ON-delay [ms].
//  10: OFF-delay [ms].

DigitalInputWithDelay* pInput = new DigitalInputWithDelay (5, false, true, 50, 0);
//  5: The pin #5 will be configured as digital input.
//  false: internal pullup will be deactivated.
//  true: input state inverted.
//  50: ON-delay [ms].
//  0: no OFF-delay.
```

The function `bool Read ()` must be called cyclically on the created object to read the input, evaluate the read state and the elapsed time and return the delayed state.

Example:
```c++
bool debouncedState = input.Read ();
bool debouncedState = pInput->Read ();
```

A reset method `void Reset ()` allows resetting all cached states and elapsed times.
Example:
```c++
input.Reset ();
pInput->Reset ();
```

## Dependencies
- Arduino

## Notices

### Other digital signals (= any boolean variables)

If you are looking for debouncing a digital signal, that does not come from a digital input, try the library __SignalWithDelay__, available at [Github repository][Github_SignalWithDelay] and [PlatformIO registry][PlatformIO_SignalWithDelay].

### Updates

The github repsitory (link above) may contain newer versions of the library and/or enhancements and corrections in the README.\
Code changes will be published in the PlatformIO registry soon after, but other types of changes may appear delayed because creating a new version number --which is requires for every publication-- is pointless if only the README or other non-code-related files are changed.



[Github_DigitalInputWithDelay]: https://github.com/TobiasKnauss/ArduinoLib_DigitalInputWithDelay
[Github_SignalWithDelay]:       https://github.com/TobiasKnauss/ArduinoLib_SignalWithDelay
[PlatformIO_DigitalInputWithDelay]: https://registry.piolabs.com/libraries/tobiasknauss/DigitalInputWithDelay
[PlatformIO_SignalWithDelay]:       https://registry.piolabs.com/libraries/tobiasknauss/SignalWithDelay
