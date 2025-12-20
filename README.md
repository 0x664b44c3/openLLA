# openLLA - open source LLA (Large Lens Adapter)

AN Open Source / Open Hardware universal Large Lens Adapter

## Project goal

This project aims to collect all the relevant components of a
cross-vendor compatible Large Lens Adapter / System Camera Adapter
under an open license and give the information gathered in that process
one place to be found.

## Scope

### Mechanical components

Currently postponed, as old LLAs that fit specific obsolete cameras are still available at a reasonable price.
If you want to contribute, this would be very welcome, though.


### Lens control

The main functionality of any LLA is mechanically and electrically interfacing the lens.
Typical broadcast box lenses come with a 36pin "centronics" style electrical interface,
and standardized mounting points.

Translates between analog/serial lens control interfaces and allows
control and readback of the lens functionality from a remote station (aka CCU).

#### Simple Electrical adapter

At the bare minimum an adapter from the 12pin HR10A camera connector to the 36pin connector is needed.
This cable can be made with hobbyist skills. Wiring diagram is provided in this project.

Box lenses typically consume significantly more power than ENG lenses, so power should be provided by means of
a separate source and not from the lens connector. An XLR4, HR10A 4pin or D-TAP connector are good choices here.

The remaining signals can be routed through between the camera and the lens directly, but depending on
the lens and camera some further interfacing may be well-advised.

#### Serial Lens Control Wedge

A small microcontroller based module that speaks the commonly used
serial lens control protocol (based on an old Fujinon protocol)
and can translate e.g. Iris control from digital to analog and back.

It is installed between the camera and the lens and intercepts the serial control channel
to allow remote control of fullservo lenses from an auxilliary control channel
as well as add map features provided by addon hardware to an existing control interface.

This module may be used standalone inline with a "normal" ENG style lenses
to e.g. adapt older broadcast lenses to some modern entry level cameras
like the BMD™ Ursa™ which, depending on model, do not support analog iris control
or need some digital interaction with the lens to properly detect it.

It also can produce the focus / zoom control voltages to a box lens in analog mode
allowing full control of early HD era glassware on modern cameras.

It might get enhanced at some point to allow full closed loop digital servo control
of analog lens drive boxes.

Iris Control/Follow DAC and ADC are included on this module.

#### High Resolution Control Voltage module

An addon to the lens control wedge. It provides 16 bit DAC/ADC channels to convert
lens control signals from serial to analog and back (e.g. adding digital zoom/focus follow)
as well as providing a cross-vendor interface for analog zoom/focus demands.

#### Large Lens Connector

Replaces the simple cable adapter mentioned above and routes the various control voltages as well
as tally to the lens's connector.

### Tally

The tally subsystem collects tally info from various sources and redistributes it to all tally-capable subsystems.

The easiest variant simply takes a dry contact tally signal and routes it to the lens connector (see adapter cable guide).

A more advanced system can integrate several types of tally signalling.

## Camera interconnect "back back" part

To interface ENG cameras to larger scale infrastructure (routers, switchers, tally signalling, etc.) there exists a range of vendor specific
solutions. This project aims to provide a universal RCP bridge plus a modular video-over-fiber module.

### RCP bridge

The RCP bridge routes vendor specific RCP protocols over an IP link. Initially support for Sony and Panasonic ENG cameras is planned.
In addition a generic ethernet channel will be provided.

### SDI signal Conversion

#### Tier 1

Initial design; simply converting SDI electrical to optical by means of a cable receiver and an SFP and vice versa.
BOM cost per endpoint should be below 25€ plus SFP if no reclocking is used.
A reclocked version will add several ten euros per channel.

#### Tier 2

Adding an FPGA to the equation would allow embedding intercom audio, SDI ancilliary data control channel (e.g. used by BMD) and similar features.

#### Tier 3

Moving from an entry level FPGA with serdes to a SoC would allow transport of video using SMPTE-2022-6 or SMPTE-2110

### Intercom

Adding at least one intercom circuit over an ethernet link. Most likely adapting the two circuit ENG/PROD schema used in many professional setups.
Intercom from several cameras could be converted to partyline or 4-wire intercom in a central location.
Additionally either SDI de-embedded audio or Audio-over-IP could be used to allow routing at least two stereo pairs of "program" audio to the camera.

### Viewfinder interface

Especially when re-using existing hardware as a starting point for the LLA there generally exists an interface for viewfinders.
If such are available it makes a lot of sense to allow using them. These generally take in 12V, analog YPbPr or SDI video plus tally over
some vendor specific connector.

The aforementioned FPGA in the SDI-over-fiber module might be used to perform digital-to-analog conversion or to add metadata/OSD on an SDI link.

### Tally hub

The tally hub module integrates with any other modules that may require or provide tally info, such as the intercom MCU, the viewfinder interface or the (optional) FPGA in the fiber link module.

Tally inputs and outputs planned

 * dry contact / control voltage interface
   * tally in from camera (e.g. Panasonic™ has red tally present on its 12V out connector)
   * tally out for use on DC out connectors (e.g. for viewfinders)
 * simple RF link (using a low bitrate ISM band RF link)
 * networked tally over wifi or cable
   * support of the TSL protocol over UDP
   * simple JSON REST interface
   * eventually others
 * RS-485/422 TSL send and receive
 * can function as a bridge between formats and interfaces
   * e.g. convert TSL/networked TSL to RF tally
 * SDI embedded tally
 * LTC / SDI-VITC either from camera or from the remote station (e.g. user bits for tally signalling)
 * Tally embedded in the RCP channel of the camera

### Sync generation

Unless provided via the SDI backchannel a frame reference signal "house black" should be generated from a common timing source (e.g. PtP on the control link)


