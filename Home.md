Welcome to the zMIDI wiki!

## Getting started

First up, the Web MIDI API is [still a draft!](http://www.w3.org/TR/webmidi/), as such it is

* likely to change (though several revisions of the original spec have already been made)
* very badly supported by any browser other than Google Chrome ;)
* so experimental, you must deliberately activate it in chrome://flags

However, it has reported to work on pretty much any environment that runs Google Chrome, i.e. Windows, OS X, Linux, Chrome OS, Android, etc.

The prerequisite for using Web MIDI is actually not so much the browser, but the hardware! MIDI devices must be connected to the system prior to starting the browser in order to be detected and usable. Some USB MIDI devices won't play nice, but by routing their MIDI-Out via DIN cables into the MIDI-In of a soundcard should make them usable.

## The zMIDI classes and Objects

Here we document all the Objects provided by zMIDI to make working with MIDI ... well, _easier_. Instead of having to write numerous switches and comparing hexadecimal values, zMIDI provides an Event-based mechanism to broadcast incoming messages and changes to make more sense on both a musical level and for developers.

The Objects are :

### zMIDI

Documentation in progress. More on this soon.

### zMIDIEvent

Is a wrapper that describes an incoming MIDI message. It has already mapped itself to correctly collect the message data values and has a enumerated type identifying the _type_ of message.

The zMIDIEvent _types_ are :

    zMIDIEvent.NOTE_ON            = 0;
    zMIDIEvent.NOTE_OFF           = 1;
    zMIDIEvent.AFTERTOUCH         = 2;
    zMIDIEvent.CONTROL_CHANGE     = 3;
    zMIDIEvent.CHANNEL_MODE       = 4;
    zMIDIEvent.PROGRAM_CHANGE     = 5;
    zMIDIEvent.CHANNEL_AFTERTOUCH = 6;
    zMIDIEvent.SYSEX              = 7;
    zMIDIEvent.QUARTER_FRAME      = 8;
    zMIDIEvent.SONG_SELECT        = 9;
    zMIDIEvent.SONG_POSITION      = 10;

And the _properties_ of a zMIDIEvent are:

* *type* enumeration number mentioned above
* *value* numerical data value (i.e. note number for NOTE_ON and NOTE_OFF types), or controller value (i.e. CONTROL_CHANGE type)
* *velocity* numerical velocity for the event
* *channel* numerical identifier of the MIDI channel used (likely 0-16)
* *port* numerical port identifier of the event source (MIDIInput port in zMIDI-Object)
* *sysex* boolean indicating whether zMIDIEvent was a Sysex event
* *sysexValue* Uint8Array containing the Sysex message (only populated when _sysex_ is true)

### SysexBuffer

Used internally by zMIDI when incoming messages are [Sysex](http://electronicmusic.wikia.com/wiki/System_exclusive) messages. As these messages can be quite long by their nature, this buffer is used to store the progress of the incoming message, until its end has been received.

Its values are then stored inside a Uint8Array value inside the zMIDIEvents _sysexValue_-property.

### MIDINotes

A convenience class that can be used to convert a MIDI note number into a Value Object that makes more musical sense, i.e. by providing a _note name, note octave and frequency in Hertz_.

The solo *getPitchByNoteNumber*( MIDInoteNumber) converts a MIDI note number (i.e. the _value_ of a zMIDIEvent during NOTE_ON and NOTE_OFF event types) into an Object :

    {
        note: string,
        octave: number,
        frequency: number
    }

e.g. : MIDI number 69 would be a A4 (A-note at 4th octave) at 440.0 Hz