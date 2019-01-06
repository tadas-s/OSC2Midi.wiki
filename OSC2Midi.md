# Supported OSC messages

## Currently implemented

`/midi/cc/{cc}` + 1 float32 argument from 0 to 127.

Sends control change message `{cc}` with rounded 1st argument value.

In case of TouchOSC it works best with:
  * Fader V or H
  * Rotary V or H
  * Encoder

`/midi/cc/{cc1}/{cc2}/{ccN}/{index}` + 1 float 32 argument from 0 to 127

`cc1`..`ccN` - Multiple control codes.
`index` - Index of the control code where to send the rounded value.

In case of TouchOSC it works best with:
  * Multifader V or H

For example, Microkorg amplifier ADSR is controlled via CCs 73, 75, 70, 72. Creating a 4 fader
multifader with name `/midi/cc/73/75/70/72` will allow controlling all four ADSR parameters.

## To be implemented / ideas

`/midi/channel` + 1 integer argument

Set default channel to argument.

`/midi/channel/{channel}`

Set default channel to `{channel}`.

`/midi/channel/{channel}/cc/{cc}` + 1 float argument

Same as `/midi/cc/{cc}` but sent to a specific channel instead of global/default one.