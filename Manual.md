# How to Use

***

As with any other EDA, the extension relies on the user placing all the verilog files (names sources) in the src folder of the workspace before continuing.

The extension runs verilog files using three parts that is derived from how iverilog is used

1. the iverilog command to create a "object" file : `verilog-runner:Run File`
2. the vvp command to execute the "object" file : `verilog-runner:Check Outputs`
3. gtkwave to see the dump: `verilog-runner:See Waveform`

***

## Writing the verilog files

It is important that when writing the testbench to dump a dumpfile named "dump.vcd" with appropriate dumpvars.

Typically

`initial begin
    $dumpfile("dump.vcd");
    $dumpvars;
...
end`

This will allow the extension to call a gtkwave 

***

## Workspace Structure

After completing the verilog codes place them in a folder called src

Like this

![image](https://github.com/tridot64/verilog-runner/assets/66559772/41cc2379-826a-4920-90eb-e1dd9a863858)

***

## Running the extension

Now use the commands in row to generate waveform for your verilog files from vscode!!

use `ctrl` + `shift` + `p` for command palette

1. run `Run File` command. 
![image](https://github.com/tridot64/verilog-runner/assets/66559772/cf41df29-1edd-4505-a53c-ec0de61b8324)

2. select the top file, usually the testbench
![image](https://github.com/tridot64/verilog-runner/assets/66559772/09545f81-f475-4086-ab2d-95b895a3d420)

3. select the terminal
![image](https://github.com/tridot64/verilog-runner/assets/66559772/c6ddfa18-cb95-4b88-bb80-5d8b8612ee12)

4. you should now see the "object" file in you workspace along with a filepath.txt 

5. now open the command palette and run the `Check Outputs` command

6. Select the "object" file in the menu and select the terminal as done previously.

7. You should now see a dump.vcd in the workspace that can be used by gtkwave.

8. To see the waveforms, Open Command Palette and run the `See Waveform` command
![image](https://github.com/tridot64/verilog-runner/assets/66559772/40d7f79e-5896-44e3-9112-b6e08e7be9d0)



