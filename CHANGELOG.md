## 26C31 dev

**From this version on, only the Monomachine MKII with +Drive is supported.** I do not have access to a MKI model, so I can't promise features will work on it.

### Changelog

#### SONG MODE

- Added new SONG row type BRIDGE, which continues into another SONG without a gap in playback. In EDIT SONG, select END on the last row and turn LEV down to change it to BRIDGE, or up to change it back
  - SONG field is the SONG to continue with. It starts from its first row
  - SNAP field is the snapshot that SONG is in. `---` is the loaded snapshot. A number is another snapshot, whose patterns and kits are loaded from the +Drive in the background while the current SONG keeps playing
  - Bridges only play once they are armed. Open the SONG menu (KIT in SONG mode), then FUNC + YES arms them and FUNC + NO disarms them. The SONG LED flashes in time with the tempo while they are armed. They are disarmed at start-up and when a snapshot is loaded
  - Until a bridge is armed and ready, the row before it repeats, so playback never stops at a bridge
  - **Save your work to a snapshot before using a bridge to another snapshot.** The patterns and kits it loads overwrite those in the working memory from A01 and kit 001 upwards, apart from the ones playing. The loaded snapshot number does not change, so saving afterwards writes them into that snapshot
  - The GLOBALs, DigiPro waves, BBOX bank and MMS bank of the loaded snapshot stay in use
  - Unsaved changes to the SONG being left are discarded at every bridge
  - Bridges to another snapshot need the internal clock, and do not play in POLY mode or during a SysEx transfer. The row before them repeats and BRIDGE ERR is shown. Bridges within the loaded snapshot do not have these limits
- Improved the speed of opening the main SONG screen. EDIT SONG now stays responsive during playback at fast tempos
- Scrolling through SONG rows with FUNC + LEV now keeps up with fast turns
- Fixed the first step of a SONG playing twice after PLAY when TRANSPORT or MIDI CLOCK was off in GLOBAL > CONTROL > CONTROL OUT2. If the first row had an OFS, a wrong step played first
- Fixed SONG rows of five or more steps ending three steps early when the next row's OFS was at or after the end of the row. This only happened with TRANSPORT, MIDI CLOCK and PRG CHANGE on in CONTROL OUT2
- Fixed a short pause between MIDI Start and the first MIDI clock when starting a SONG
- Fixed SONG rows occasionally playing a wrong step range, or sending a wrong program change, when edited just as they were about to play
- Fixed program changes not being sent again after a SONG row was edited or another SONG was loaded
- Fixed CLEAR and UNDO of a SONG that is not loaded ignoring its PRG OVERRIDE values
- Fixed SONG row cloning showing ROW CLONED when there was no free program for the new row. It now shows NO FREE PRG
- Fixed empty pattern insertion always showing INSERT FAILED, and SONG row cloning not recognising empty patterns
- Fixed stock bug where closing SONG mode with the MUTES or TRANSPOSES window of EDIT SONG open could corrupt the display or cause a crash

#### MACHINEDRUM LINK

- BRIDGE rows can also load a snapshot on a connected Machinedrum at the same moment, chosen with the second value after SNAP. Requires supported firmware on the Machinedrum, connected in both directions (MIDI OUT and MIDI IN)
  - `---` leaves the Machinedrum's snapshot as it is, `FLW` loads the same number as on the Monomachine, `NAM` loads the snapshot with the same name, and a number loads that snapshot. `FLW` and `NAM` are only available when the bridge leads to another snapshot on the Monomachine
  - If the Machinedrum cannot load the snapshot, the screen shows the reason (e.g. MD NO SNAPSHOT, MD NO SPACE or MD BUSY). The Monomachine asks again each time the row before the bridge repeats
  - If a Machinedrum that was connected stops answering, a prompt appears while the row repeats. YES tries again, also after the Machinedrum has been switched off and on. NO continues without it. If no Machinedrum has answered since start-up, the Monomachine continues alone without a prompt
- The Machinedrum is now told the first row of a SONG before playback starts, so its first step is no longer late when it has to change pattern. This requires matching firmware on the Machinedrum. With TRANSPORT, MIDI CLOCK and PRG CHANGE all on in GLOBAL > CONTROL > CONTROL OUT2, SONGs therefore start 40 ms after pressing PLAY
- Fixed the Machinedrum missing SONG rows, or following them late, when MIDI OUT was busy, when a row was chosen or edited in the last steps before it played, or when the first row was only two steps long
- Fixed the Machinedrum starting the current SONG row again when a paused SONG was continued with PLAY. It now continues from the same step as the Monomachine
- Fixed the Monomachine ignoring every further row of another machine's SONG it was following, until the next START, if it had missed a single MIDI clock
- Fixed a Monomachine following another Monomachine's SONG changing rows two steps too early, and leaving out some rows of 2 to 4 steps

#### CUSTOM MACHINES

- Added custom machines (MMS). These are extra synthesis machines that are loaded over SysEx and appear in EDIT KIT beside the built-in ones
  - The Machinedrum's custom machines (MDS) use a different format. The two are not interchangeable
- Custom machines are kept on the +Drive in 128 banks of 48 slots. Each snapshot remembers its own bank, as it does its BBOX bank
- Added GLOBAL > FILE > MMS MANAGER to receive, send, rename, erase, copy and paste the machines in a bank. INFO shows a machine's details, and SNDALL sends the whole bank
  - The BANK column selects the bank that is shown. Any bank can be edited, not only the loaded one
  - If a machine cannot be received, the screen shows why, for example DATA LOST, BANK LOCKED or DSP MEM FULL
- Added GLOBAL > FILE > MMS BANKS to load, create, rename, clear, copy, paste and lock banks. The NONE row above bank 001 unloads custom machines altogether
- MEMORY in MMS BANKS makes room for more or larger custom machines by switching off groups of built-in machines: DDRW/DENS, BBOX/SBOX, WAVE, VO-6, SID, FX, FM+ and SWAVE. The choice is stored with the bank and applies while that bank is loaded
  - Machines that are switched off are hidden in EDIT KIT. Tracks that use them are silent, and kits are not changed
  - DigiPro waves cannot be received while DDRW/DENS is off
- MMS MANAGER and MMS BANKS can only be used while the sequencer is stopped
- FORMAT DRIVE also erases the MMS banks

#### MACHINE CHANGES

- Added new machine GND>VOICE, which lends its voice to the track before it. For example, GND>SIN on track 1 with GND>VOICE on tracks 2 and 3 plays three-note chords from track 1 ([#39](../../discussions/39))
  - Several GND>VOICE tracks in a row combine, for up to six voices. They follow the sound, parameter locks, level and MIDI CCs of the track they belong to, and their own pages and trigs currently have no effect
- Fixed stock bug where the Monomachine could freeze, or lose its sound until it was switched off and on, during playback of some demanding kits
- Fixed OSC RESET having no effect on SID and SWAVE>ENS
- Fixed SBOX cutting out or jumping when LOOP was changed from PING to OFF or WRAP during playback
- Fixed SBOX sometimes playing a sample chosen by the note, at the wrong pitch, instead of the one selected with SAMP. This could happen on any trig, seemingly at random
- Fixed SBOX playing the previous sample when SAMP was turned up to some values (e.g. 16 or 32), and END and LPOS stopping just short of the end of the sample when turned up to 127
- Fixed BBOX occasionally ignoring STRT set to LEGACY in GLOBAL > AUDIO > BEHAVIOUR for a single trig

#### +DRIVE & SNAPSHOTS

- Fixed stock bug where quick snapshot selection saved over a locked snapshot when QUICK MODE was set to CHANGE
- Fixed stock bug where FACTORY RESET, or loading a snapshot, could save over an existing snapshot if the +Drive had not been read correctly
- Fixed DigiPro waves and DigiBank names possibly being damaged at start-up when a BBOX bank was loaded at the same time

#### KIT & TRACK WORKFLOW

- Changed track swapping. Before, there was one way to swap tracks (in EDIT KIT), which moved a track's machine together with its melody in every pattern using that kit. There are now three, depending on what you want to move:
  - **Machine only:** press FUNC + LEFT / RIGHT in EDIT KIT
  - **Melody only:** in PATTERN mode, hold the selected TRACK and press UP / DOWN
  - **Whole track:** in PATTERN mode, hold the selected TRACK, then FUNC, and press UP / DOWN. The melody, sound, mute state and corresponding SONG mute data all move
  - All three also work in MIDI mode. The synth and MIDI track of the same number always move together, as they share their LFOs
- Added PRUNE LOCKS to the super CLEAR menu (FUNC + hold CLEAR). It removes parameter locks, ARP locks, microtiming and conditions that are redundant, which frees up space for other locks. With REC on, it acts on the selected track, otherwise on all tracks. Note that it cannot be undone
- Kits now load faster on pattern changes
- Fixed stock bug where UNDO after CLEAR MACHINE replaced the track's ASSIGN, key tracking and TRIG settings with older ones
- Fixed stock bug where UNDO TRACK could corrupt the display or freeze the menus when TRACK SETUP was open
- Fixed a refused paste between a synth and a MIDI track still pasting conditions, length, speed and microtiming
- Fixed track swapping sometimes changing the OFS, LEN or PRG OVERRIDE values of SONGs made with stock firmware, and disturbing the swing of tracks 1 and 2 during playback
- Fixed UNDO after pasting leaving conditions, length and speed as pasted if another pattern had been received over SysEx in between

#### ARPEGGIATOR

- Added reload of the ARP panel (PARAM PAGE UP or PARAM PAGE DOWN + TEMPO), which returns the track's ARP parameters to those the pattern was loaded with. Add FUNC to do the same for the ARP panel for all tracks
- CONTROL ALL in the ARP panel now changes all twelve tracks, synth and MIDI
- ARP trigs with an OFFS value now blink, and are only switched on or off with a short press, so a trig can be held to look at its OFFS
- Fixed new parameter locks and PASTE TRACK being refused after CLEAR PATTERN in a pattern that had ARP locks
- Fixed ARP locks being lost or left behind after UNDO TRACK, page CLEAR / PASTE, and TRIG + CLEAR
- Fixed steps with only ARP locks no longer blinking after a parameter button was pressed, losing their trigless trig in step recording, and keeping it after their last lock was cleared
- Fixed ARP encoders jumping after a lock had been refused because the pattern's locks were full
- Fixed stock bug where the light that runs along the trig keys in the ARP panel also followed the arpeggiator of the other side's track with the same number, such as MIDI track 1 while synth track 1 was open, and so could run at the wrong speed

#### TRIG CONDITIONS & MICROTIMING

- Halving the melody duration no longer refuses dense rhythms. Trigs that end up at the same position are merged
- Fixed a trig with -1 or +7 microtiming, or a swung trig on a track at 1/2x or 3/4x, making all other tracks play slightly early from then on
- Fixed microtimed trigs at pattern changes: a +7 trig on the last step was not played, and an early trig belonging to the next step of the old pattern was played although the pattern had changed
- Fixed conditions counting incorrectly on tracks with a length of one step
- Fixed conditions changing after PASTE NOTE and UNDO NOTE, and PASTE TRACK filling up the pattern's conditions unnecessarily
- Fixed a trig's own condition being lost after undo, paste or shift when it was the same as the TRACK CONDITION
- Fixed old microtiming being pasted onto newly copied trigs in rare cases
- Fixed conditions occasionally not restarting on a pattern change, or staying those of the old pattern after receiving a pattern over SysEx
- Fixed damage from switching off during a save: CLEAR PATTERN now also clears damaged microtiming, and an interrupted first start after updating from 26510 or 26512 no longer puts wrong conditions on trigs

#### SEQUENCER / PARAMETER PAGES

- Demanding patterns now keep their tempo and timing at up to 300 BPM in far more cases. If a pattern is still too demanding, the display slows down and LFOs update less often before the tempo is finally affected
- Added reload of the current parameter page for all tracks (PARAM PAGE UP or PARAM PAGE DOWN + FUNC + TEMPO)
- Reloading a parameter page no longer shows a message, and leaves the SYNTHESIS page alone if the track's machine has changed since the kit was saved
- TRACK LED BLINK set to TRIG or BOTH now also shows trig activity in MUTE MODE, and no longer blinks for trigless trigs
- Page transposition, and copy and paste of pages and trigs, now accept chords that contain the same note twice
- Moved the LFO indicators beside the parameters slightly, for better readability
- Fixed stock bug where deleting a note from some chords damaged other notes of the pattern
- Fixed a second page CLEAR or PASTE bringing back older values after the page, or the TRACK SETUP settings, had been changed in between, and page CLEAR on trigs acting as UNDO
- Fixed SWING drifting on tracks with their own length when WRAP AFTER was above 64 or INF
- Fixed tracks with their own length losing their position after more than two hours of playback, or showing the wrong step while stopped
- Fixed WRAP AFTER and CHAIN AFTER using the wrong duration for one-step tracks with their own speed
- Fixed TRACK SETUP: UNDO after selecting another track left the pasted speed playing, a track could briefly fall back to 1x after paste, undo or clear, and LEV could step the wrong way after using UP / DOWN or a TRIG
- Fixed recording on MIDI tracks using the length and speed of the synth track with the same number
- Fixed MULTI MAP keys ignoring LEN, and only using OFS for the first pass
- Fixed the PAGE LEDs not following the selected track or a pattern received over SysEx while stopped, the TRIG LEDs keeping the track length after switching to PTTRN SETUP, and the SWING view lighting steps past the end of the track
- Fixed the LEV value staying on the screen after a window was opened over it, or after switching to the MIDI tracks

#### BBOX

- BBOX MANAGER can now be browsed while the sequencer is playing. Transfers and edits still require it to be stopped ([#82](../../issues/82))
- Snapshots without a BBOX bank of their own now load the STOCK bank, instead of keeping the one that was loaded before
- Improved the reliability of sample transfers: damaged packets are requested again, the Monomachine waits when the other device asks it to, 96 kHz samples are always recognised, and a transfer that cannot continue is cancelled with a message ([#82](../../issues/82))
- COMPRESS BBOX SEND is now changed with LEFT / RIGHT only. Turning LEV could switch it by accident
- Fixed LEV moving erratically in BBOX MANAGER ([#82](../../issues/82))
- Fixed pressing PLAY while receiving samples blocking MIDI input until STOP was pressed
- Fixed snapshots still naming the loaded BBOX bank after it was erased, which showed MISSING at the next start
- Fixed FORMAT DRIVE not erasing the BBOX banks, without a message, in rare cases
- Fixed several naming issues: RENAME refusing to open or starting from the wrong character, and a name entered in another menu possibly renaming the BBOX bank instead
- Fixed several display issues: the snapshot browser not updating its BBOX name, BBOX BANKS staying at WAITING, and quick selection staying open without a message when LEFT / RIGHT was pressed while a bank was loading
- Fixed a freeze when loading a BBOX bank after receiving an odd number of DigiPro waves
- Fixed possible clicks while a BBOX bank was loading, and a rare case of a damaged or silent bank after a failed load or a refused ERASE

#### MIDI / GLOBAL

- Added OUT DELAY in GLOBAL > CONTROL > CONTROL OUT2, from -100 to +100 ms. Below 0, MIDI clock is sent ahead of the Monomachine's own sound, for connected devices that respond late. Above 0, MIDI clock and the sequencer's MIDI notes are delayed
- Added TRIG KEYS in GLOBAL > AUDIO > BEHAVIOUR. SCALED (default) gives every trig key its own note in the scale, as in 26B09. LEGACY repeats corrected notes as in earlier versions, which keeps the root on the same keys
- GLOBAL > FILE is now a single scrolling list
- MIDI clock is now steadier during busy patterns
- Fixed stock bug where connected devices could run one MIDI clock ahead after PLAY
- Fixed stock bug where connected devices could end up ahead of the Monomachine after a pause: occasionally by one MIDI clock, and by several if a SysEx dump was being sent at the time
- Fixed stock bug where parameter encoders jumped back to their old value after a value had been received over MIDI (CC or NRPN), and the display sometimes did not show the last value received
- Fixed copy, paste, clear and undo of a GLOBAL leaving out the settings added by this firmware
- Fixed stock bug where a GLOBAL that was pasted, cleared, undone or received over SysEx only took effect after selecting it again
- Fixed stock bug where the trig keys and joystick kept using the MIDI channel of the previous GLOBAL after another one was selected
- Fixed MIDI ECHO set to OFF still passing on controllers, program changes and pitch bend, and silencing the trig keys on MIDI OUT with KEYBOARD set to INT+OUT
- Fixed stock bug where trig keys ignored BASE CHANNEL and CHANNEL SPAN on MIDI OUT with KEYBOARD set to INT+OUT, and were silent on tracks whose channel would pass 16
- Fixed stock bug where notes kept sounding if a trig key was released in a different mode from the one it was pressed in
- Fixed stock bug where notes held during an All Notes Off message (CC 123) were silent the next time they were played, and then hung
- Fixed notes left hanging on MIDI OUT, and held keys sounding on after their release, when changing to a pattern with another kit
- Fixed notes left hanging on MIDI OUT when a key was held while the track's transpose changed
- Fixed the display not following when a track is selected over MIDI, and the track being selected on the wrong side (synth or MIDI) in some cases

#### SYSEX

- Requests for a SONG now also return its PRG OVERRIDE values
- A pattern or GLOBAL received from stock firmware now starts with default values for everything this firmware adds (conditions, track lengths, microtiming etc.), instead of keeping those of the slot it is stored in
- SYSEX RECV > VERF now also checks the data added by this firmware
- Added a request for the panel LEDs: `F0 00 20 3C 03 00 64 02 F7` returns `F0 00 20 3C 03 00 64 02 <18 packed bytes> F7`, in the same 7-bit encoding as the screenshot request. It decodes to the number 14, followed by 14 bytes of LED state. `F0 00 20 3C 03 00 64 03 F7` returns both the screen and the LEDs
- Fixed stock bug where dumps requested during playback were cut off by notes, or made the sequencer stumble. Very large patterns can still be cut off
- Fixed dumps received outside of SYSEX RECV being stored in a slot chosen there earlier, or ignored after VERF had been selected
- Fixed SYSEX RECV > SPEC giving patterns the conditions, lengths and microtiming of their neighbour after a damaged message
- Fixed a crash when pressing YES on SYSEX SEND while a dump was already being sent
- Fixed stock bug where damaged dumps could overwrite other data
- Fixed stock bug where kits containing an unknown machine caused crashes. Tracks with an unknown machine are now set to GND

#### OTHER

- The start-up menu can now be opened without switching off. While stopped, hold FUNC + KIT + BANK GROUP + PARAM PAGE UP + PARAM PAGE DOWN. It contains TESTMODE, EMPTY RESET, FACTORY RESET, SOFT RESET, MIDI UPGRADE and SEND UPGRADE. The same keys leave MIDI UPGRADE and SEND UPGRADE again
- Improved the speed of the display, especially with windows and menus open
- Fixed crashes during playback on units without a +Drive
- Fixed stock bug where the Monomachine froze when more MIDI was sent than MIDI OUT could take
- Fixed stock bug where very demanding patterns at high tempos could cause crashes or lost button presses, and pressing STOP in a pattern with many parameter locks could cause a crash
- Further optimisations to RAM usage, sequencer processing, the ARP panel and menus, and several fixes for rare crashes

#### UPDATING FROM 26B09

- Track swapping in EDIT KIT no longer moves sequences or changes SONGs. To move a track together with its sequence in the current pattern, hold TRACK, then FUNC, and press UP / DOWN. This only changes the current pattern, so other patterns that use the same kit will play with the swapped sounds. The kit isn't saved automatically

## 26B09 beta

### Changelog

#### ARPEGGIATOR

- Added parameter locks for SPD, MODE, PLAY, RNGE, OJMP and LEN, plus the AMP, FLT and LFO switches on synth tracks ([#64](../../discussions/64))
  - With ARP open, REC on shows the normal sequencer trigs for lock editing; REC off retains the arpeggio rhythm and offset editor
  - ARP locks share the existing 62-parameter lock capacity with normal parameter locks
- Redesigned the ARP panel with separate AMP, FLT and LFO encoder controls and a visible LEN field controlled by LEV
- Added CONTROL ALL for all available ARP parameters (FUNC + encoder)
- Holding an ARP rhythm TRIG and pressing FUNC + UP / DOWN now changes its OFFS in octaves
- Added a return animation for the ARP panel when OFFS closes

#### TRIG CONDITIONS & MICROTIMING

- Expanded trig conditions with all k:n ratios through 8:8, additional probabilities, PRE / !PR and NEI / !NE
- Conditions can now affect trigs, parameter locks or both. Hold TRIG + TEMPO to change the target
- Added microtiming for synth and MIDI trigs. Hold one or more TRIGs and press SCALE to open the editor, then use LEFT / RIGHT or LEV to adjust ([#62](../../discussions/62))
  - Timing can be moved seven eighth-step increments earlier or later
  - Press LEFT + RIGHT together to return to +0, or the timing inherited from a SWING trig
  - Added a small 1px graphic at the bottom of the note panel to preview a microtimed value without opening the full microtiming panel
- Trigs with a condition (or microtiming) now blink alongside parameter-locked trigs

#### SEQUENCER / PARAMETER PAGES

- Added multi-trig actions ([#41](../../discussions/41), [#31](../../issues/31)):
  - Copy a group of trigs with their spacing, or paste one copied trig to every held destination
  - Edit notes, chords, parameter locks and conditions across the held selection
  - Lock and condition clear/undo actions apply to the held selection, with messages showing the affected trig count
- Added page transposition (SCALE + UP / DOWN in REC mode). Add FUNC for octave steps ([#54](../../discussions/54))
- Added melody duration changes (SCALE + FUNC + LEFT / RIGHT in REC mode), halving or doubling trig spacing, including microtiming, without changing track speed
  - Keep SCALE held to reverse duration edits and recover the original trig positions; releasing SCALE commits the result
  - Halving can add microtiming: step 8 becomes step 4 +4, and step 9 +4 becomes step 5 +2. Timing rounds to the nearest eighth-step
- Added reload of the current parameter page from the saved kit (PARAM PAGE UP or PARAM PAGE DOWN + TEMPO)
- Parameter-page LEDs now indicate locks on held trigs - other pages containing locks blink
- The TRIG SELECT LEDs now indicate trig types present on held trigs
- Updated SLIDE-view colours and lock blinking so slide trigs and parameter locks remain distinguishable
- The trig keyboard now plays distinct notes in tonal scales rather than repeating corrected pitches
- Corrected MHA and MME scale pitch mapping
- Fixed stale trig LEDs after paste, clear, undo
- FUNC + LEFT / RIGHT can now move notes in chords in octave steps

#### BBOX

- Added a BBOX sample manager for receiving, sending, naming, erasing and auditioning individual samples
  - Accessible from GLOBAL > FILE > BBOX MANAGER. Sample transfers support standard MIDI SDS and the shared compressed sample format used by compatible Machinedrum custom firmware
  - COMPRESS BBOX SEND in +DRIVE SETTINGS chooses the outgoing format. Armed receive accepts either format
  - Banks can be created, renamed, erased and locked. The factory STOCK bank remains immutable
- Replaced the previous whole-bank BBOX SysEx exchange with sample transfers through BBOX MGR
- Improved BBOX bank loading, startup restoration, sample transfers and menu responsiveness
- Fixed a crash when switching BBOX banks
- Improved +Drive compatibility for BBOX management ([#82](../../issues/82))
- Added quick DigiBank and BBOX bank selection alongside the quick Snapshot selector (navigate with LEFT and RIGHT)

### MACHINE CHANGES

- Changes to DPRO>BBOX:
  - STRT parameter changes now apply to subsequent retriggers without requiring a new note ([#37](../../discussions/37))
  - STRT parameter now covers the full length of the sample instead of only half (this can be toggled in GLOBAL > AUDIO > BEHAVIOUR)
  - Added new parameter END, supporting reverse playback
- Added new machine: DPRO>SBOX, which selects a fixed sample independently of the note being played
  - Includes chromatic playback, STRT, END, OFF/WRAP/PING looping and loop position
  - C4 plays at the sample's original speed; C1 plays at one eighth of that speed
  - STRT, END and loop-position changes can affect playback while a sample is running

#### KIT & TRACK WORKFLOW

- Added OSC RESET in KIT > TRIG > TRIG TRACK. This restarts oscillator phase on sound triggers ([#36](../../discussions/36))
- Added PRE / POST filter routing for SRR. Hold FUNC + YES and turn SRR left or right to change its position without changing the amount
- Added a shortcut to open EDIT KIT directly in Pattern mode (KIT + PARAM PAGE UP or DOWN)
- You can now copy all TRACK SETUP params from PTTRN SETUP with PAGE + COPY. (A copied single TRACK SETUP can still be pasted to all tracks while viewing PTTRN SETUP, as before)
- Track swapping (FUNC+LEFT/RIGHT while in EDIT KIT) no longer saves the kit automatically
- Improved track swapping speed
- Fixed track copying restarting playback ([#84](../../issues/84))
- Fixed rapid TRACK and PAT transpose encoder turns accumulating incorrect changes, including during playback ([#79](../../issues/79))
- Fixed LFO page operations and track swaps unintentionally changing LFO routing ([#87](../../issues/87))

#### SONG MODE

- Reworked EDIT SONG's XTR field, splitting them into BPM and MUT fields
- Added a separate SONG mute editor, accessed with YES on the MUT field
- Improved SONG row navigation, including circular navigation of rows using the loaded pattern, and preference for a queued row when opening the editor
- Changed shortcut to open EDIT SONG at the currently selected row from FUNC + PAGE UP + PAGE DOWN to KIT + PAGE UP/DOWN
- Fixed the SONG opening and closing animation dropping frames
- Improved responsiveness of EDIT SONG panel, duration calculation and kit name preview
- Fixed SONG parameter values becoming stale after changing tracks or parameter pages ([#80](../../issues/80))
- Fixed SONG title-mask redraws when kit names change width
- SONG row cloning now allocates unused explicit PRG OVERRIDE values independently for each output
- Fixed PAGE indication at SONG row boundaries with non-1x track speeds, and track LED restoration between short rows ([#60](../../issues/60), [#81](../../issues/81))

#### MIDI / GLOBAL

- Added support for incoming SONG link messages, allowing Monomachine Pattern mode to follow another Monomachine's SONG row pattern, offset and length
- Added USE P-LOCKS in GLOBAL > CONTROL > CONTROL IN. During playback, incoming MIDI notes can use the receiving track's parameter locks at its current sequencer step
- Moved MIDI ECHO from MIDI ROUTING into CONTROL IN
- Added OFF / TRK / TRIG / BOTH choices for TRACK LED BLINK, allowing track activity to appear on trig LEDs as well as the track LEDs
- Added indicators beside parameters assigned to LFOs
- Added CONTROL ALL value highlighting, shown while FUNC is held and cleared when FUNC is released
- All menu navigation now has wrapping from last to first option and vice versa (blocked when doing accelerated navigation with FUNC)
- Refined GLOBAL menu layout to acommodate more space

#### OTHER

- Firmware now uses compression to create more space; boot time is slower as a result
- Added a screenshot SysEx request: `F0 00 20 3C 03 00 64 F7` returns sixteen messages, each `F0 00 20 3C 03 00 64 01 <chunk> <74 packed bytes> F7`, with `<chunk>` from `00` through `0F`, using Monomachine’s standard 7-bit SysEx encoding, decoding to 64 bytes. The decoded chunks can then be concatenated into a native Monomachine LCD bitmap layout (a 128×64, 1-bit bitmap stored column-major, bottom-to-top, MSB-first).
- Further optimisations to RAM usage, CONTROL ALL, ARP editing, sequencer processing, SONG editing and BBOX actions

#### UPDATING FROM 26A09

- Existing kits with DPRO>BBOX are migrated to include the new param END set to 127
- DPRO>BBOX's STRT param now defaults to covering full range of the sample (instead of only half). Choose LEGACY in GLOBAL > AUDIO > BEHAVIOUR to return the previous STRT range
- Existing BBOX banks remain readable without erasure or conversion. Individual sample edits adopt the new bank format
- Older whole-bank BBOX `.syx` backup files are no longer supported. To convert them you can either (1) import them on the previous beta 26A09, update the firmware to 26B09 or later, and then export via BBOX MGR > SEND > ALL, or (2) import the bank syx file to my legacy BBOX bank builder web app, export to SDS, and then import the SDS via BBOX MGR > RECEIVE
- Existing P2 (20%) and P7 (70%) conditions become 25% and 75% respectively
- Existing TRACK LED BLINK settings retain OFF / TRK. Select TRIG / BOTH to enable the new trig LED activity indication if desired
- Track swapping no longer automatically saves the current Kit

## 26A09 beta

### Changelog

#### BBOX BANKS

- Added BBOXBANKS, allowing you to store 32 custom BBOX sample banks on supported +Drive units, alongside the original STOCK bank
  - Accessible from GLOBAL > FILE > BBOX. Banks are sent and received via SysEx
  - Each bank contains 24 sample positions sharing approximately 2.86 seconds of audio. Sample lengths can differ
  - Snapshots remember their assigned BBOX bank, and the snapshot browser displays that assignment
  - +Drive usage and FORMAT DRIVE now include BBOX bank storage

#### PATTERN / KIT WORKFLOW

- Added shortcuts allowing you to copy, paste, clear and undo patterns other than the one currently loaded (BANK A-H + FUNC + TRIG + COPY/PASTE/CLEAR). Queued patterns are protected
- Added a persistent MANAGE BANK A-H message while holding BANK + FUNC for inactive-pattern editing
- Added CLONE PATTERN (BANK + FUNC + YES), which copies the current pattern into the next adjacent pattern slot and its live kit, including unsaved edits, into an available kit slot
  - Stopped playback selects the copy immediately; running playback queues it for the next pattern change
  - The destination pattern is overwritten. The source kit's saved contents are left unchanged
  - The copied kit is renamed automatically: KIT026 becomes KIT027, TEST-A becomes TEST-B, and TEST becomes TEST2
- Added empty pattern insertion shortcuts (BANK + FUNC + LEFT / RIGHT). These move the neighbouring run of occupied patterns towards an empty slot, making room on that side of the current pattern. SONG references and explicit program overrides follow the moved patterns
- Added track swapping in EDIT KIT (FUNC + LEFT / RIGHT). Track sounds, sequence data and associated settings move together across patterns using that kit
- Added shortcuts in KIT LOAD/SAVE to jump to the previous or next empty or unassigned kit slot (FUNC + PAGE UP / PAGE DOWN)
- Fixed stock bug where clearing a track in EDIT KIT sets GND>SIN's TUNE to -64 instead of 0 ([#71](../../issues/71))

#### PARAMETER PAGES / TRIGS

- Added Trig Preview (hold a TRIG + TRIG SELECT), allowing you to audition a stored synth trig with its parameter locks ([#48](../../discussions/48))
- Added parameter-page copy, paste, clear and undo (hold PAGE UP or PAGE DOWN + COPY/PASTE/CLEAR). These act on the eight parameters of the current page; repeating PASTE or CLEAR performs undo ([#45](../../discussions/45))
- Added parameter-page randomisation (PAGE UP or PAGE DOWN + YES) ([#49](../../discussions/49))
- Added parameter-page 'drunk' adjustment (PAGE UP or PAGE DOWN + NO), which moves each eligible parameter up or down by a small random amount
  - Drunk adjustment leaves AMP VOL and synth LFO PAGE, DEST, TRIG and WAVE unchanged, and keeps AMP DIST at 0 or above. MIDI LFO PAGE and DEST are also excluded
- Sequencer page copy, paste, clear and undo now respect TRIG SELECT, affecting only the selected AMP, FILTER or LFO trig positions. ALL retains the complete-page action
- Sequencer page actions now operate on SWING or SLIDE trigs while their respective panels are open, with matching COPY/PASTE/CLEAR/UNDO messages
- Improved ARP parameter display responsiveness during playback
- ASSGN tab navigation now wraps from the first tab to the last and vice versa

#### TRACK / PATTERN SETUP / TRANSPOSE

- Split TRACK in WRAP AFTER and CHAIN AFTER into SHORTEST and LONGEST. These follow the shortest or longest track's effective length, taking its speed into account. PTTRN SETUP shows the followed track and its length
- Added LONG/SHORT MODE to GLOBAL > SEQ > PATTERN SETUP, with options ALL TRKS, IGNORE MUTED, IGNORE MIDI and IGNORE BOTH. These determine which tracks SHORTEST and LONGEST consider
- Added new SCALE options to the TRANSPOSE menu: MHA, MME, DOR, PHR, LYD, MIX, LOC and EDO ([#63](../../discussions/63))
  - When EDO is selected, KEY becomes TET, with divisions of 5, 7, 8, 9, 11, 13, 17, 19, 22, 23, 24 and 31
  - EDO tuning applies to internal synth tracks; MIDI tracks retain ordinary MIDI notes
- Fixed changing TRACK CONDITION removing explicit trig conditions that temporarily match the track default
- Fixed trig-condition handling for FILTER, LFO, NOTE OFF and trigless trigs

#### SONG MODE

- Added a selectable ROW column as the default EDIT SONG focus
- Added PRG OVERRIDE (YES on the PAT field in EDIT SONG). Each row can send up to four program changes on independently configurable MIDI channels
- Added a shortcut to duplicate a SONG row together with its pattern and kit into available slots (FUNC + LEFT in EDIT SONG). Empty slots are preferred. Other slots unused by the current SONG may be overwritten after confirmation
- Added a SONG duration estimate in EDIT SONG. Infinite LOOP/JUMP/HALT sections are not included
- Updated EDIT SONG layout, with smaller ROW/PAT text and revised column spacing
- The focused row's assigned kit is now shown in the EDIT SONG title
- The main SONG screen now previews the hovered row's kit name alongside the song name
- Added quick access to EDIT SONG at the currently highlighted row (FUNC + PAGE UP + PAGE DOWN from the main SONG screen)
- Added main SONG screen navigation shortcuts:
  - FUNC + UP / DOWN moves four rows at a time
  - FUNC + PAGE UP / PAGE DOWN jumps to the first / END row
  - FUNC + either PAGE key + UP / DOWN finds the previous / next row using the currently loaded pattern
- Added EDIT SONG navigation shortcuts:
  - FUNC + LEV scrolls rows; clicking LEV scrolls four rows at a time
  - FUNC + PAGE UP or PAGE DOWN jumps to playing row
- Improved EDIT SONG parameter-editing responsiveness
- SONG row BPM editing and display now use the supported playback range of 30-300 BPM, plus the unset value ([#57](../../issues/57))
- Fixed the playing-row arrow disappearing during short SONG loops ([#59](../../issues/59))
- Fixed PAGE LEDs indicating the wrong page at SONG OFS/LEN boundaries ([#60](../../issues/60))
- Fixed adding or removing a trig in EDIT SONG causing the next parameter edit to jump ([#72](../../issues/72))
- Fixed stale SONG row information after loading a snapshot
- Fixed LEV's value not appearing when enabling SONG mode with MULTI ENV or TEMPO open

#### MIDI / AUDIO ROUTING

- Added MD Link, allowing a compatible Machinedrum firmware to follow the Monomachine's SONG pattern changes and row positions, including OFS & LEN positions
- Added MIDI ECHO in GLOBAL > SEQ > MIDI ROUTING. OFF disables retransmission of incoming live MIDI messages while retaining MIDI input, recording, sequencer output, clock and transport. The setting is saved per GLOBAL and defaults to ON
- Added an A/B input level in GLOBAL > AUDIO > ROUTING, allowing you to monitor the inputs without an INP machine. Use RIGHT to focus it and LEV to adjust; clicked LEV moves in larger steps, and OFF mutes the input mix
- Improved MIDI sequencer and arpeggiator timing

#### OTHER

- Added text-input shortcuts: FUNC + NO removes the previous character and FUNC + CLEAR clears the field ([#44](../../discussions/44))
- Fixed stock bug where leaving the snapshot manager through the KIT shortcut could cause later COPY/PASTE/CLEAR actions to attempt to operate on snapshots instead of the intended data
- Added a crash screen showing the firmware build, fault address, registers and playback context when a processor exception is caught
- Mitigated a crash when using CONTROL ALL
- Further optimised RAM usage

## 26910 release

### Changelog

- Fixed incorrect trig LED behaviour when switching from PTTRN SETUP to TRACK SETUP ([#58](../../issues/58))
- Fixed PAGE LEDs not consistently reflecting the selected track's length ([#60](../../issues/60))
- Fixed PAGE LEDs staying on or off during short SONG loops depending on the row's OFS value ([#60](../../issues/60))

## 26725 beta (hotfix)

### Changelog

- Fixed SYSEX SEND sometimes truncating extended data messages at TURBO MIDI speeds
- Added validation to extended data during SYSEX RECV

## 26725 beta

### Changelog

- SYSEX SEND > ALL, PAT+KIT, SONG+P+K and GLOBAL now include extended data as part of the sysex backup. Stock data remains backward compatible: restoring a backup made with the custom firmware onto stock 1.32B will simply discard the extended data messages at the end of the backup
- SONG row parameters OF & LN have been extended past the 64 step limit to 512 steps in order to acommodate track lengths & speeds ([#42](../../discussions/42))
  - You can adjust OF & LN by 16 steps at a time with FUNC + LEV
  - Column width for OF & LN, and other SONG mode fields, have been adjusted to acommodate triple digits
  - OF, LN & XTR have been changed to 'OFS', 'LEN' and 'X'
- Fixed SYSEX RECV > SPEC not working for ext data backups
- Fixed pasting transpose while transpose panel is open not updating LEV position for the new transpose value
- Fixed regression where causing transpose changes during playback would mute tracks that have legato turned off
- Fixed stock bug where switching POLY mode on/off during playback could mute tracks when MULTI ENV > SUS is set to 0 ([#51](../../issues/51))
- Fixed stock bug where MULTI ENV parameter changes would not persist while POLY mode is active
- Entering or exiting EDIT mode (REC) now switches between PATTERN SETUP and TRACK SETUP without closing the window ([#43](../../discussions/43))
- CHAIN AFTER can now be adjusted 16 steps at a time with FUNC + LEV
- Fixed playhead in wrong position for the first step of a pattern when CHAIN AFTER is not a multiple of 16 ([#52](../../issues/52))
- Fixed editing SONG row parameters during playback causing values to jump after transitions between patterns assigned to different kits ([#23](../../issues/23))
- Fixed stock bug where CLEAR>UNDO SONG ROW does not work
- Fixed stock bug where CLEAR SONG ROW does not clear transpose data that contains per-track transpose values
- Fixed ext data not being reset when creating a new snapshot or when performing an EMPTY RESET

## 26719 beta

### Changelog

- Various optimisations across the board - will likely introduce regressions
- Fixed pasting MELODY to MIDI track causing pages 3 and 4 to fill with trigs ([#21](../../issues/21))
- Fixed switching POLY mode on/off during playback causing audio to stop
- Fixed PATTERN mode sometimes inheriting SONG row lengths and restarting early after leaving SONG mode ([#30](../../issues/30))
- Fixed note tails of previously selected POLY tracks switching their synth/machine source to the newly selected POLY track, where they should retain their own
- Fixed track LED blink sometimes staying off when clearing a pattern ([#29](../../issues/29))
- Fixed issue where adjusting track setup or pattern setup values with LEV after previously using LEV for something else would cause the value to change in the opposite direction for one step ([#32](../../issues/32))
- Fixed pattern setup parameter values not updating on pattern changes ([#34](../../issues/34))
- Fixed issue where adjusting pattern setup parameters would become stuck in one direction after a pattern change ([#34](../../issues/34))
- Fixed incorrect playhead position after disabling SONG mode, or after transitioning to a row ([#23](../../issues/23))
- Fixed playhead reaching one step past the OF/LN range in SONG mode while track is set to 2x or 3/2x speed
- Fixed the UNDO actions for both NOTE LOCKS and TRIG COND being armed by clearing one of either
- Fixed PASTE>UNDO NOTE not undoing the trig condition
- 'PATTERN STP' has been changed to 'PTTRN SETUP' ([#43](../../discussions/43))
- You can now set audio routing while in POLY mode ([#22](../../issues/22))
- Navigation between columns in expanded super menus is now done with left/right arrow ([#47](../../discussions/47))
- LEV value preview is now permanently displayed while in SONG mode

## 26711 beta

### Changelog

- CONTROL ALL now works with the LEV parameter ([#5](../../issues/5))
- SPP now respects per-track loop lengths, speeds, and WRAP AFTER setting, including in SONG mode ([#19](../../issues/19))
- Fixed not being able to edit trig conditions while in STEP REC (mode 1)
- Fixed transpose not applying on a pasted track or pasted melody during playback ([#4](../../issues/4))
- Fixed FUNC+LEFT/RIGHT not shifting condition data with trigs
- Fixed SysEx track selection not refreshing source track in POLY mode
- Fixed stock bug where notes in POLY mode get stuck after various actions (changing track, pattern, etc.)
- Fixed stock bug where PASTE>UNDO TRANSPOSE does not work
- Fixed stock bug where muting a track that is being triggered by another track, and then unmuting it, causes trigs that were muted during that time to remain muted later
- Fixed stock bug where muting a track that is being triggered by another track would not mute its active ARP sequence ([#18](../../issues/18))
- Fixed stock bug where the playhead is not shown for the initial step triggered by SPP
- Fixed LIVE REC mode not respecting track loop length, speed and wrap when inputting from external MIDI, or when CONTROL OUT 1 > KEYBOARD is set to INT ([#20](../../issues/20))
- Fixed FUNC+LEFT/RIGHT sometimes resurrecting deleted/off-length trigs after reboot or pattern load when shifting tracks with loop lengths longer than 16 steps ([#6](../../issues/6))
- Fixed UNDO PATTERN not restoring track & pattern setup values consistently
- Fixed LEV value preview appearing in SWING SETUP
- Fixed stock SONG MODE row-loop trick regression, so that selected row OF/LN loops continue after returning to pattern mode
- Fixed hidden stock SCALE speed sometimes causing tracks set to 1x to double-trigger ([#14](../../issues/14))
- Fixed POLY mode track LED blinking not working when using internal or external keyboard
- Fixed POLY mode current track LED always blinking despite not being allocated a voice
- Fixed off-length locks blinking on the trig LEDs after shortening a track ([#15](../../issues/15))
- Cleaned up unused ext data migration code

## 26531 beta

### Changelog

#### TRIG CONDITIONS

- Major alterations to the TRIG CONDITIONS feature:
  - To save SRAM space for future features, there is now a maximum of 64 trig conditions allowed per pattern
  - Added TRACK CONDITION option to the TRACK SETUP menu. This lets you set a default condition for all of the trigs on a track to follow
  - Only trig conditions that differ from the TRACK CONDITION value contribute to the maximum 64
  - There is now an indicator to show when a trig condition differs from the default. This is in the form of an inverted box around the value
  - Due to the newly imposed 64 maximum trig conditions, ****upgrading to this beta WILL destroy any conditions that are past the 64 max, for each pattern currently loaded on the device****.
  - Existing condition data is migrated on boot, snapshot load, and SysEx receive. During migration, conditions are kept only up to the new 64 condition limit. As always, if any data is critical, make sure to back it up first.
- Added TRIG + (click) LEV to clear a trig condition
- Fixed CONDITION data not sticking on trigless trigs, note off, FILTER or LFO trigs
- Fixed Lx / !Lx and one-shot trig conditions breaking when WRAP AFTER = INF ([#2](../../issues/2))
- Fixed Lx / !Lx and one-shot trig conditions using stale or incorrect cycle state in some cases ([#2](../../issues/2))
- Fixed multi trig TRIG POS not respecting trig conditions
- Fixed trig conditions on step 1 not applying directly after pattern change

#### TRACK / PATTERN SETUP

- Entering or exiting EDIT mode (REC) now closes the PATTERN SETUP or TRACK SETUP window if present
- Fixed PATTERN SETUP window blocking viewing trig LEDs, page LEDs, and playing notes
- Tweaked PATTERN SETUP window appearance and controls (swapped arrow left/right with up/down)
- Fixed UNDO TRACK SETUP actions not working after you release PAGE
- Changing track speed mid-playback now waits until the next step before applying
- Navigating to another track should no longer put you on an invalid page if that track has a shorter length

#### LIVE REC / STEP REC

- Fixed appearance of the trig LEDs at 1/2x speed or below while LIVE REC is active
- Fixed STEP REC (Mode 1) not opening TRACK SETUP window on FUNC+PAGE
- Fixed STEP REC trig placement not adhering to track speed
- Fixed not being able to use TRIG buttons to set the STEP REC playhead position beyond the first page
- Fixed STEP REC LEDs showing false yellow trigs on pages 2+
- Fixed STEP REC playhead falling outside of track length when switching from a longer track to a shorter track (resolves by clamping)

#### COPY / PASTE / CLEAR / UNDO

- Fixed playback restarting after pasting a track, pattern, track setup or pattern setup
- Fixed PAGE + PASTE/CLEAR not having UNDO actions
- Fixed wide box on super COPY/PASTE menu despite no additional options
- Fixed super COPY/PASTE/CLEAR/UNDO menu being accessible while the PATTERN SETUP window is open. This also fixes the '(...) PATTERN' message from showing briefly when doing a PATTERN SETUP action
- CLEAR/UNDO 'TRACK' is now 'TRACK TRIGS', and does not touch TRACK SETUP data. COPY/PASTE/UNDO is unchanged - it still manages both TRACK TRIGS and TRACK SETUP data together. This matches behaviour on the Octatrack.
  - You can still clear a track fully (both TRACK TRIGS and TRACK SETUP together) by using the super CLEAR TRACK (FUNC + hold CLEAR)
- Fixed UNDO MELODY not affecting trig conditions
- Fixed UNDO MACHINE and LOCKS not working

#### OTHER

- Fixed transpose not applying when adjusting during playback
- Fixed transpose being undone on STOP after pattern change had occurred during playback
- Added TRACK LED BLINK toggle in GLOBAL > CONTROL > MECH SETTINGS
- Fixed uneven PAGE LED blinking at 3/4x and 3/2x speeds
- Fixed track LED blink missing trigs around wrap
- Slightly increased duration of track LED blink while below frequency cap
- Track LED blinking now occurs from any source - external MIDI, trig buttons, multi trig, trig pos, etc. This includes muted tracks that are externally triggered (yellow blink)
- Fixed FUNC+LEFT/RIGHT only shifting trigs within the first page
- Fixed song mode not adhering to per-track loop lengths & wrap after value
- Fixed external MIDI input to set notes not working when speed is not 1x ([#3](../../issues/3))
- Fixed SYSEX RECV crashing on receiving ext data backups
- Fixed ext data syx backups being loaded into empty patterns or trigs
- Fixed a lockup caused by CONTROL ALL under heavy use

## 26512 beta

### Changelog

- Fixed playhead lagging behind trigs
- Fixed playhead not adhering to WRAP AFTER = INF
- Fixed LIVE REC mode not respecting track loop length, speed and wrap
- Fixed FUNC+PAGE not opening TRACK SETUP window while in LIVE REC mode
- Added FUNC+CLEAR/COPY/PASTE/UNDO to PATTERN SETUP window
- Added UNDO to actions that affect TRACK SETUP params
- CLEAR PATTERN now clears TRACK SETUP and PATTERN SETUP params
- Fixed new SysEx command IDs colliding with stock status commands. It was necessary to move some of the new SysEx commands:

```text
Updated commands:

Track select:           F0 00 20 3C 03 00 66 <idx> F7


Updated ext data commands:

Dump current global:    F0 00 20 3C 03 00 62 00 F7
Dump global:            F0 00 20 3C 03 00 62 01 <idx> F7
Dump global range:      F0 00 20 3C 03 00 62 02 <idx> <idx> F7
Restore global:         F0 00 20 3C 03 00 63 <idx> 01 <data> F7
```

## 26510 beta

### Changelog

- Added TRIG CONDITIONS (L1, L2, !L2, L3, !L3, L4, !L4, 1S, !1S, P1, P2, P5, P7, P9) + new menu options & shortcuts for copy/paste/clear (details below)
- Added per-track LOOP LENGTH and SPEED settings + new menu options & shortcuts for copy/paste/clear (details below)
- Added new SPEED options (1/2x, 1/4x, 1/8x)
- Added WRAP AFTER and CHAIN AFTER settings
- Added GLOBAL > SEQ > PATTERN SETUP (MIDISEQ category renamed to SEQ)
- Removed SONG slots 13-24 to make space for new data
- Added new SysEx commands for requesting the extended data stored in the region previously used for SONG slots 13-24 (dumps can also be accepted back in via SYSEX RECV)
- Added new SysEx command for changing currently selected track:
    `F0 00 20 3C 03 00 72 <idx> F7`
    (00..05 = synth tracks 1-6, 06..0B = MIDI tracks 1-6)
- Added value indicator when adjusting LEV
- Added quick kit reload shortcut: FUNC + TEMPO (TAP TEMPO remapped to TEMPO + TEMPO)
- Added 'CTL AL' esque feature where you can control a parameter across all tracks relatively, with FUNC + A-H (this currently does not include the first 5 LFO params or MIDI track params)
- Track LEDs now blink on trigs during playback
- Added pattern-start SysEx event: `F0 00 20 3C 03 00 73 <pattern_idx> F7`
- Attempted to fix a rare bug where a track's pitch gets stuck higher than it should be after a pattern change, possibly due to a stale transpose value
- Removed animated boot splash
- Inherits additions from MNMX X.01A firmware, including the kit workspace SysEx command and CC out on track muting

#### TRIG CONDITIONS

- Conditions are accessible by holding a trig, found to the right of the base note of a trig, beneath the piano UI in the bottom left. The condition can then be changed by turning LEV.
- L1 is default and acts the same as a normal trig.
- L2 means play only on the second instance (e.g. 2, 4, 6, etc.), whereas !L2 means don't play on the second instance (e.g. 1, 3, 5, etc.) L3, !L3, L4 and !L4 follow suit.
- 1S means 'oneshot' - play once and never again. !1S is the opposite - don't play once, then always play.
- P1 = 10% chance to play, P2 = 20%, P5 = 50%, P7 = 70%, P9 = 90%.
- L-type conditions and oneshots are reset on STOP > PLAY or pattern changes.
- Conditions can be cleared per-track via FUNC + CLEAR (hold) and selecting COND.
- Conditions on a particular trig can be cleared with TRIG + FUNC + CLEAR. Clearing param locks remains accessible with TRIG + CLEAR.
- Removing a trig clears its condition.
- COPY MELODY action also includes trig condition data.

#### PER-TRACK LOOP LENGTH & SPEED

- The SCALE SETUP menu is now split into the PATTERN SETUP or TRACK SETUP menu.
- The PATTERN SETUP menu is accessible while REC is off, and the TRACK SETUP menu is accessible while REC is on.
- In TRACK SETUP, you can set the currently selected track's loop length anywhere from 2 steps to 64 steps, and set the track's speed (1x, 3/4x, 3/2x, 2x), including new slower speeds (1/2x, 1/4x, 1/8x).
- In PATTERN SETUP, you will find WRAP AFTER and CHAIN AFTER.
- WRAP AFTER controls after how many steps track loops are reset back to step 1. It can be set to anywhere from 2 steps to 1024 steps, to INF steps (no wrapping), 'TRACK' (wrap at the end of the longest track's loop, factoring in speed too), and 'GLOBAL' (use the GLOBAL PATTERN SETUP's WRAP AFTER setting - accessible via GLOBAL > SEQ > PATTERN SETUP). You can quickly move through these values with FUNC + LEV.
- CHAIN AFTER controls at what interval the currently playing pattern is permitted to transition to another pattern. For example, if you set CHAIN AFTER to 16 steps, pressed play, and then queued up a pattern change - the transition to that pattern would occur at the next 16 step interval. You can set CHAIN AFTER anywhere from 2 to 64 steps, as well as 'TRACK' (transition at intervals equal to the length of the longest track's loop, factoring in its speed too), and 'GLOBAL' (use the GLOBAL PATTERN SETUP's CHAIN AFTER setting - accessible via GLOBAL > SEQ > PATTERN SETUP).
- On first initialisation/migration, untouched pattern track lengths are seeded from the pattern's existing stock scale length, and speed follows the stock pattern speed.
- While the TRACK SETUP window is open, PAGE + COPY / PASTE can copy TRACK loop settings to other tracks. PAGE + CLEAR resets the track to 16/16, 1x.
- While the PATTERN SETUP window is open, pasting track settings (PAGE + PASTE) will apply those settings to all tracks at once. PAGE + CLEAR will clear all track settings.
- By default, WRAP AFTER and CHAIN AFTER are both set to GLOBAL, and the global WRAP AFTER and CHAIN AFTER are set to INF and TRACK respectively.

#### SYSEX BACKUPS

- To maintain compatibility with stock pattern & kit backups, the extended data is backed up & restored as separate messages, using separate SysEx commands. You can make dump requests for this data using the following new SysEx commands:

```text
Ext data commands:

Dump current pattern:   F0 00 20 3C 03 00 6E 00 F7
Dump pattern:           F0 00 20 3C 03 00 6E 01 <idx> F7
Dump pattern range:     F0 00 20 3C 03 00 6E 02 <idx> <idx> F7
Restore pattern:        F0 00 20 3C 03 00 6F <idx> 01 <bytes> F7

Dump current global:    F0 00 20 3C 03 00 70 00 F7
Dump global:            F0 00 20 3C 03 00 70 01 <idx> F7
Dump global range:      F0 00 20 3C 03 00 70 02 <idx> <idx> F7
Restore global:         F0 00 20 3C 03 00 71 <idx> 01 <data> F7
```

The new firmware can also restore ext data backups via SYSEX RECV as you would other backups, but is not yet included in SYSEX SEND > ALL, PAT+KIT, SONG+P+K, etc.
