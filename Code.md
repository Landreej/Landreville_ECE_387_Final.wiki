There are two separate Arduino files for each Arduino board. The code for the Arduino Mega uses the Adafruit GFX library for the text display on the LED Matrix, the RGBMatrixPanel library to interface with the LED Matrix, the SPI library for serial communication, and the Adafruit BLE UART library to interface with the Adafruit Bluetooth Low Energy Breakout Chip.

The integral part of the code is the interface with the Bluetooth Low Energy chip. This chip receives signals from my phone which tell the Arduino what to do. My phone sends a packet of information via Bluetooth as 4 byte length floats each time a button is pressed. These floats give all the information of the buttons pressed, and can be used to tell the other pieces what to do. 

        `if((char)buffer[2] == '1' && (char)buffer[3] == '0'){`

        `Serial.println("Playing Song #1");`

        `//set a pin high to other arduino`

        `digitalWrite(pin1, HIGH);`

        `delay(50);`

        `digitalWrite(pin1, LOW);`

        `songSelect = 1;`

        `displayInfo();`

      `}`

The code above shows how the Bluetooth packet can be decoded easily, and shows an example of what each button would tell the code to do. In this example, you can see that it reads that button 1 has been pressed, writes a high signal to pin1 (which goes to the other Arduino), changes the songSelect variable, and signals the display to update with the new track number.
