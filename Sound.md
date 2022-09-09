The sound system in APF is very simple and the HDL to interact with it is fairly portable between cores. APF recieves a i2s signed 16-bit stereo signal at 48kHz.

* [APF Audio Docs](https://www.analogue.co/developer/docs/bus-communication#audio)

## Standard Implementation

The standard audio implementation shared between most cores so far utilizes a shift register to shift individual bits of the audio signal into the i2s bus. APF expects 16 active bits and 16 spacer bits. The standard implementation shifts the signal left 16 times, then continues sending the last bit of the audio signal.

```verilog
// output the next bit
audgen_dac <= audgen_sampshift[31];

...

audgen_lrck_cnt <= audgen_lrck_cnt + 1;

if(audgen_lrck_cnt < 16)
begin
  // only shift for 16 clocks per channel
  audgen_sampshift <= {audgen_sampshift[30:0], 1'b0};
end
```

Since the signal is stereo, you then repeat this process for the right channel.

### Mono

For mono signals, choose what volume level you will play at, and duplicate the signal for both channels (remember that it's signed, so we leave the first bit empty).

```verilog
synch_3 #(.WIDTH(32)) s5(mono_sound ? 32'h70007000 : 32'b0, audgen_sampdata_s, audgen_sclk);
```

### Stereo

For stereo signals, you need to separate the left and right channels as part of the 32 bit word going into the shifter.

```verilog
assign sample_data = {1'b0, channel_left, {14{1'b0}}, 1'b0, channel_right, {14{1'b0}}};
synch_3 #(.WIDTH(32)) s5(sample_data, audgen_sampdata_s, audgen_sclk);
```

TODO: Add audio IP to simplify this