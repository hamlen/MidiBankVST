# MidiBank

*MidiBankVST* is a utility VST3 that saves incoming MIDI CC messages into 16 *banks*, one for each MIDI channel.  It outputs only the MIDI messages for the bank that is currently active (selected by adjusting *MidiBankVST*'s **Bank** parameter), saving any message received on any other channel until that channel's bank becomes the active one.  Changing the **Bank** parameter therefore causes *MidiBankVST* to transmit all saved CC values for the new bank that differ from the old bank.  This allows you to use a single MIDI display device to view the status of multiple different input devices, switching between them by changing *MidiBankVST*'s **Bank** parameter.

For example, if you connect the outputs of two MIDI keyboards to *MidiBankVST*, one sending on channel 1 and the other sending on channel 2, and you connect the output of *MidiBankVST* to a single MIDI display device, then switching *MidiBankVST* between Bank 0 and Bank 1 will reset the MIDI display device to show the current state of the first or second keyboard, respectively.

*MidiBankVST* also responds to two special SysEx messages:

- 0xF0 0x00 0xF7: Resets all saved CC values for all banks to zero.
- 0xF0 0x01 *mm* ... *mm* 0xF7: Causes *MidiBankVST* to immediately transmit the current saved CC values of selected controller numbers for the current bank.  Data bytes *mm* ... *mm* form a bit mask that identifies which controller numbers to transmit.  The bit mask consists of the low 7 bits of each byte *mm* in little endian order (least significant bytes first).  For example, to transmit the values of CCs 0, 1, 7, and 9, send SysEx message 0xF0 0x01 0x03 0x05 0xF7.  (The data bytes 0x03 0x05 encode binary value 00001010000011, in which bit 0 (the rightmost, lowest significance bit), bit 1, bit 7, and bit 9 are set.)

### Change History

* v1.0: initial release
* v1.1: bug fix for sysex processing
