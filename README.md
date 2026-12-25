Arduino Electronic Voting Machine
A simple four-candidate electronic voting machine built with an Arduino, a 16×2 I2C LCD, five push buttons, and two LEDs.

The LCD displays the vote count for candidates A, B, C, and D. Each candidate button adds one vote. Pressing the result button displays the winner, a tie, or a message if no votes were cast. After displaying the result, the machine resets all vote counts to zero.
Features
- Displays four candidate names and their live vote counts.
- Registers votes through individual push buttons.
- Uses an LED to provide feedback when a vote is registered.
- Calculates and displays the winner when the result button is pressed.
- Displays Vote Tied if no candidate has a unique highest vote count.
- Displays No Vote Polled if the result button is pressed before any votes are cast.
- Resets all vote counts after displaying the result.
Components Required
- Arduino board (such as an Arduino Uno)
- 16×2 LCD with an I2C interface
- 5 push buttons
  - 4 candidate buttons
  - 1 result button
- 2 LEDs
- Appropriate current-limiting resistors for the LEDs
- Jumper wires
- Breadboard
- USB cable / suitable Arduino power supply
Pin Connections
Component	Arduino pin
Candidate A button	D7
Candidate B button	D6
Candidate C button	D5
Candidate D button	D4
Result button	D3
Vote indicator LED	D12
Result indicator LED	D13
I2C LCD SDA	Board's SDA pin
I2C LCD SCL	Board's SCL pin
LCD VCC	5V (if supported by the LCD module)
LCD GND	GND
Connect the other side of each push button to GND. The sketch sets the button pins HIGH after configuring them as inputs, enabling the Arduino's internal pull-up resistors on boards that support this behavior. Therefore, a pressed button is read as LOW.

Connect each LED through an appropriate current-limiting resistor. The LCD's I2C address in the sketch is 0x27; change it in the code if your LCD module uses a different address.
Required Arduino Libraries
Install the following library through the Arduino IDE Library Manager:
- LiquidCrystal_I2C
Wire.h is included with the Arduino platform.
How It Works
1. Startup: The LCD displays IDT G5, followed by Electronic Voting Machine.
2. Voting screen: The LCD shows candidates A, B, C, and D.
3. Casting a vote: Pressing a candidate's button increments that candidate's count. The vote indicator LED on D12 turns on briefly.
4. Displaying the result: Pressing the result button on D3 checks all four vote counts.
   - A, B, C, or D is displayed as the winner if that candidate has strictly more votes than every other candidate.
   - Vote Tied is displayed if there is no unique highest count.
   - No Vote Polled is displayed if all vote counts are zero.
5. Reset: After the result message, all vote counts are set to zero and the machine returns to the voting screen.
Upload Instructions
1. Open sketch_nov15a.ino in the Arduino IDE.
2. Install the LiquidCrystal_I2C library.
3. Connect the components according to the pin-connection table.
4. Connect the Arduino to your computer.
5. Select the correct board and COM/serial port in the Arduino IDE.
6. Upload the sketch.
7. Once the startup messages finish, cast votes using the candidate buttons.
8. Press the result button to display the result and reset the counts.
Important Notes and Limitations
- This is an educational/demo project, not a secure or tamper-resistant election system.
- Vote counts are stored in RAM. They are lost when the Arduino restarts or loses power.
- The sketch does not save voter identities or prevent the same person from voting more than once.
- The code waits for a button to be released and then applies a one-second delay. This provides basic repeat protection, but it is not a dedicated hardware/software debounce system.
- If two or more candidates share the highest vote count, the sketch displays Vote Tied.
- The result button also resets the counts after the result is shown.
Project File
- sketch_nov15a.ino — Arduino source code for the electronic voting machine.
Project: Electronic Voting Machine
Group: IDT G5
