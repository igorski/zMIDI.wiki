Welcome to the zMIDI wiki!

## Getting started

While the Web MIDI API is [still a draft!](http://www.w3.org/TR/webmidi/), it hasn't really changed much since 2015 and slowly but surely more and more browsers have [added support](https://caniuse.com/?search=midi).

So far it has been observed to work on pretty much any environment that runs Google Chrome, i.e. Windows, macOS, Linux, Chrome OS, Android, etc.

The prerequisite for using Web MIDI is actually not so much the browser, but the hardware! MIDI devices must be connected to the system prior to starting the browser in order to be detected and usable. Some USB MIDI devices won't play nice, but by routing their MIDI-Out via DIN cables into the MIDI-In of a soundcard should make them usable.

## The zMIDI classes and Objects

Here we document all the Objects provided by zMIDI to make working with MIDI ... well, _easier_. Instead of having to write numerous switches and comparing hexadecimal values, zMIDI provides an Event-based mechanism to broadcast incoming messages and changes to make more sense on both a musical level and for developers.

The Objects are :

### zMIDI

This will basically connect your hardware MIDI devices to your JavaScript application. zMIDI is a "static" Object that holds internal listener maps and connection references. zMIDI exposes the following public methods :

```
zMIDI.isSupported()
```

queries whether the current environment your application is running in actually supports Web MIDI and returns a boolean value. When false, well... too bad. :(

```
zMIDI.isConnected()
```

whether zMIDI has currently established a connection with the MIDI interface. Returns a boolean value.

```
zMIDI.connect( optSysex )
     .then( midiInputList, midiOutputList )
     .catch( error );
```
attempts to connect to the MIDI interface on the client machine. This method is a Promise and upon success will return a list of available MIDI input and output devices/ports. _optSysex_ is an optional boolean value that tells the connection that it should also receive Sysex messages, this defaults to false.

```
zMIDI.getInChannels()
```

returns a _Array< MIDIInput >_-list of all available input channels. Note if this is empty, it is likely that you must (re)attach a device and restart the browser (at the current state of the Web MIDI implementation).

```
zMIDI.getOutChannels()
```

returns a _Array< MIDIOutput >_-list of all available output channels.

```
zMIDI.addMessageListener( inputPortNumber, callback )
```

now we're talking! numerical value _inputPortNumber_ must match an index in the available *getInChannels*()-result. _callback_ is a Function that will receive a **zMIDIEvent** each time a MIDI message is broadcast to the channel with the given input port number.

```
zMIDI.removeMessageListener( inputPortNumber )
```

removes a previously added listener from the MIDIInput at the given _inputPortNumber_.

```
zMIDI.addChangeListener( handler )
```

If you wish to handle the cases where a MIDI device is attached / removed during use of zMIDI, you can attach an event handler. Upon receiving a change in connection status the handler will receive the available MIDI input and output lists as its arguments.

```
zMIDI.sendMessage( outputPortNumber, aMessage, aOptTimestamp )
```

numerical value _outputPortNumber_ must match an index in the available *getOutChannels*()-result. _aMessage_ is an Array / Uint8Array that holds three values : _event type_ (index 0), _note_ (index 1) and _velocity_ (index 2). _aOptTimestamp_ is an optional argument and indicates at what time the message should be broadcast, this defaults to the current timestamp of the performance for an immediate broadcast.

```
zMIDI.getCurrentTime()
```

retrieves the current performance time from the client.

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
* *value* numerical data value
* *number* controller|program number (for CONTROL_CHANGE and PROGRAM_CHANGE types)
* *velocity* numerical velocity for the event (for NOTE_ON and NOTE_OFF types)
* *channel* numerical identifier of the MIDI channel used (likely 0-16)
* *port* numerical port identifier of the event source (MIDIInput port in zMIDI-Object)
* *sysex* boolean indicating whether zMIDIEvent was a Sysex event
* *sysexValue* Uint8Array containing the Sysex message (only populated when _sysex_ is true)

Note that the meaning of _value_ differs depending on event types:

* Note number for NOTE_ON, NOTE_OFF and AFTERTOUCH types
* Controller number for CONTROL_CHANGE type
* Program number for PROGRAM_CHANGE type
* Pressure for CHANNEL_AFTERTOUCH type
* Least significant byte for Pitch wheel

### SysexBuffer

Used internally by zMIDI when incoming messages are [Sysex](http://electronicmusic.wikia.com/wiki/System_exclusive) messages. As these messages can be quite long by their nature, this buffer is used to store the progress of the incoming message, until its end has been received.

Its values are then stored inside a Uint8Array value inside the zMIDIEvents _sysexValue_-property.

### MIDINotes

A convenience class that can be used to convert a MIDI note number into a Value Object that makes more musical sense, i.e. by providing a _note name_, _note octave_ and _frequency_ (in Hertz).

The sole **getPitchByNoteNumber**( MIDInoteNumber)-method converts a MIDI note number (i.e. the _value_ of a zMIDIEvent during NOTE_ON and NOTE_OFF event types) into an Object :

```
{
    note: string,
    octave: number,
    frequency: number
}
```

e.g. : MIDI number 69 would be a A4 (A-note at 4th octave) at 440.0 Hz