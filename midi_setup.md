# MIDI setup

The Max4Live device (henceforth "the device") needs to speak to the NDLR and receive information from it. I recommend that you use two separate channels for this communication to avoid confusion.

* In Ableton, first check that your NDLR can be seen. Go to Preferences, Link MIDI and ensure that the NDLR appears in the Input and Output sections.

![Ableton MIDI Configuration](images/ableton_midi_config.png)

* Close the Preferences window, then make sure you're in Session View.

* Create or select an empty MIDI track, then configure MIDI From and To as shown below:

![MIDI Track configuration](images/midi_track.png)

We're going to receive information from the NDLR on channel 14 and send control
settings on channel 15. The device is configured like this by default, but you
can change the port and channel in the "NDLR Panel" [Retrieve section](ndlr_retrieve).

Both these channels are totally separate from your "music" MIDI channels, ie
the ones used for the Pad, Drone and Motifs. I recommend you maintain this
isolation between notes and CCs, if only to avoid confusion.

Make sure you've set the track to Monitor In-bound MIDI traffic. Otherwise we
won't be able to retrieve information from the NDLR.
