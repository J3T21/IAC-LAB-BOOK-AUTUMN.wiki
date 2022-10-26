# Task 1 
![](https://user-images.githubusercontent.com/116262930/197181994-c45e0134-eb4d-4efc-a079-585e8a31bd4f.png)
Counts on positive edge if en is 1 and is synchronously reset (on next pos edge) to 0 if rst is 1.
In line 13 the value of enable is added to the count value. The syntax means that a binary value with width 8-1=7 is created and the enable value is joined onto the end resulting in 00000001 + Count if enable is 1 and reset is low.
![](https://github.com/J3T21/Lab1-Counter/blob/master/images/counter_inners.jpg)
Testbench![](https://github.com/J3T21/Lab1-Counter/blob/master/images/counter_tb.jpg)
## Challenges
### 1. Modify testbench to stop counting for 3 cycles when 0x9: this requires the enable to be set to 0 once the value of 0x9 is reached and then set to 1 after 3 cycles. 
This is how I implemented this in the C++ testbench
![image](https://user-images.githubusercontent.com/116262930/197187191-7bbd5ffd-c462-4b90-8591-44e29e81b1ff.png)
This adds a condition that in between the 13th and 16th clock cycle the enable is set to 0 (this is when the counter is 0x9). It also delays the reset so the counter continues until the 20th clock cycle is reached (value = 0xD)
![](https://user-images.githubusercontent.com/116262930/197186836-8c7e8b87-3c97-4c88-b763-7e33bf230674.png)

### 2. Asynchronous reset
![](https://user-images.githubusercontent.com/116262930/197188991-648700fb-1f58-4782-8b09-54c37ff6b645.png)
This task requires changing the always_ff@ function to also apply when the reset has a positive edge which means the reset can happen at any time whenever the reset is asserted.
![Asynchronous reset](https://user-images.githubusercontent.com/116262930/197189772-111b912a-cc24-4ca8-8f3d-0259798c1c60.png)
![Synchronous reset](https://user-images.githubusercontent.com/116262930/197190173-754e582f-4572-4312-bc76-408e6fae94a3.png)
In the Async version the count can reset on the falling edge of the clock whereas the sync version has to wait until the next rising clock edge.
# Task 2 Vbuddy
Was on COM2 so put S2 in file. It works and counts when the flag is enabled and stops when the flag is disabled.
If the enable is always set to true it just counts up regardless of the flag.
We uploaded the code to our Vbuddy and see that the display works as expected and is counting up. To stop the counting at a certain number, we can click down on the rotary encode switch to toggle the vbdFlag between "0" and "1". Since enable is set to vbdFlag, when we click the switch, we are essentially toggling enable, allowing us to count up or stop at a specific number. Alternatively, we can set the flag equal to 1, to constantly go up or set it to 0 to not allow the numbers to count up.

tempImageFhlwXq


If we replace the following:

  vbdHex(4,(int(top->count)>>16)& 0xF);
        vbdHex(3,(int(top->count)>>8)& 0xF);
        vbdHex(2,(int(top->count)>>4)&0xF);
        vbdHex(1, int(top->count) & 0xF);
        vbdCycle(i+1);
With the following:

    vbdPlot(int(top->count), 0, 255);
This changes the display on our Vbuddy, to a graph. We see a straight line graph on the display, to indicate that the counter is counting up (climbing), we then toggle the rotary switch and see a flat horizontal line, indicating a steady number, no longer counting up.

tempImageIxUnKo


Task 2 Challenges
Modify your counter and testbench files so that the en signal controls the direction of counting: ‘1’ for up and ‘0’ for down, via the vbdFlag() function.
To do this, we had to change the counter.sv file to subtract "1" when the enable flag was "0" rather than pausing the count. To do this, we implemented the following code:

always_ff @ (posedge clk, posedge rst)
    if (rst) count <= {WIDTH{1'b0}};
    else if(en == 1)      count <= count + {{WIDTH-1{1'b0}}, en};
    else if(en == 0 )    count <= count - {{WIDTH-1{1'b0}}, 1};
First line defines the flip flop as usual, *** NOTE: it's still asynchronous***

Second line states that if width reset is true, we keep the width (number of bits) the same

The Third line, says that if the enable is true, the count becomes count added to a 7-bit binary number concatenated with the enable flag on the end which would have a value of 1

The last line then says that if enable is equal to "0" count becomes count minus a 7-bit binary number concatenated with the -1

This resulted in a counter that counts up then if we hit the rotary switch, counts back down. The counter can be toggled to count either up or down by pressing the rotary switch.













