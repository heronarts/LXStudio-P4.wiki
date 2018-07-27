## Overview

LX offers a number of ways to create time-synced effects based upon a musical tempo. This can be done either via custom code or by using LX's parameter and trigger modulation systems.

## The Tempo Object

The global tempo is represented by the [Tempo](http://lx.studio/api/heronarts/lx/Tempo.html) object, accessible to all pattern and effect code via ```lx.tempo```. This object exposes a few basic methods that may be queried to determine the current beat.

```lx.tempo.beat()``` returns a boolean that will be true if the metronome just clicked on a new beat in this iteration of the run-loop. This is a useful way for patterns to trigger some action on the start of every beat.

```lx.tempo.beatCount()``` returns an integer with the number of beats that have elapsed since the metronome was last triggered. This is useful for patterns that want to perform some evolving action, based upon elapsed musical time.

```lx.tempo.ramp()``` returns a double value which indicates the fraction of a beat that has elapsed since the previous beat. This value is bounded between 0-1 and forms a smooth linear ramp on each cycle of the beat.

```lx.tempo.measure()``` is similar to the ```beat()``` method, but returns the boolean value of true only once every measure has completed, based upon the number of beats per measure stored in the ```lx.tempo.beatsPerMeasure``` parameter.

Pattern code may query these methods in combination to perform custom time-based calculations.

### Tempo UI

Tempo may controlled in the UI by a dedicated section in the top toolbar.

[[/media/LXStudio-Tempo.png|Tempo]]

The left-most **Clock** drop-menu selects the clock source. The default value of *Int* uses LX's internal clock.

The **TAP** button may be engaged to set the tempo manually by a series of repeated clicks or button-presses. After three or more presses, the tempo will automatically be set to the tempo based upon the average time interval between presses. The **TAP** button also resets the value of the ```beatCount()```. Note that it may be desirable to map this button to a MIDI controller.

The **BPM** field displays and directly edits the tempo value in beats-per-minute.

The **Nudge-**/**Nudge+** controls temporarily increase or decrease the tempo as long for as the control is engaged. This is useful for making minor adjustments when manually keeping LX in sync with a remote source.

The **Enabled** control determines whether tempo trigger modulation is active. When enabled, this button flashes to indicate the beat, and any trigger modulations from the tempo object will be active.

## Trigger Modulation

The Tempo indicator may be used with LX Studio's modulation system to automatically trigger actions taking place on the start of each beat. In the example below, we see that the tempo trigger is mapped to start an Envelope running each time the beat starts. This type of mapping can be created by clicking the trigger mapping button (which looks like a bullet) or using the Command-M mapping keyboard shortcut, then clicking on the Tempo mapping indicator, and finally clicking on the modulation device that should be triggered.

[[/media/LXStudio-TempoTriggerModulation.png|Tempo Trigger Modulation]]

## LFO Sync Mode

A final mechanism for tempo-based effects is to use the **Sync** mode available on LFO modulators.

[[/media/LXStudio-LFOSync.png|LFO Sync]]

When **Sync** mode is enabled, the **Period** control switches to a pair of controls. The **Free/Lock** toggle determines whether the LFO is locked to start its cycle at the beginning of the beat cycle, regardless of when the LFO was stopped or started. If the LFO is in **Free** mode then it may be paused and restarted independently of the tempo cycle.

The **Multiplier** control determines the periodicity of the LFO relative to the tempo. A setting of *1/4* cycles the LFO once per beat, a setting of *1* cycles once per measure, a setting of *2* cycles once per two measures, etc.

