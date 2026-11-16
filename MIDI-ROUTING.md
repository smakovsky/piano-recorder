# Routing the recorder through Pianoteq (macOS)

Chain: keyboard → USB-MIDI.10 → Chrome (recorder) → IAC Driver Bus 1 → Pianoteq → speakers.

1. Install Pianoteq (standalone) and activate the license.
2. **Audio MIDI Setup** → Window → Show MIDI Studio (⌘2). If IAC Driver is not visible, click
   the rescan button. Double-click IAC Driver, tick **Device is online**, make sure a port
   ("Bus 1") exists, Apply.
3. Restart Pianoteq → Edit → Preferences → Devices: enable **IAC Driver Bus 1** and **USB-MIDI.10**.
4. In the recorder (Chrome): input = USB-MIDI.10, output = IAC Driver Bus 1.
5. **Avoid doubled notes** (Pianoteq warns about duplicate note-ON events):
   - Recommended: untick "Echo live input to MIDI output" in the recorder. Keep both inputs in Pianoteq.
   - Alternative: keep echo on and disable USB-MIDI.10 in Pianoteq.
   The echo setting is saved per profile, so save a profile once it works.
6. The metronome uses MIDI channel 10, which Pianoteq plays as a pitched note. Turn it off
   when the output is Pianoteq.
