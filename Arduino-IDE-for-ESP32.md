## Contents
- [Installing the Arduino IDE](#installing-the-arduino-ide)
- [Installing the ESP32 Board in Arduino IDE](#installing-the-esp32-board-in-arduino-ide)

---
## Installing the Arduino IDE
![Download IDE](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Arduino_IDE_for_ESP32/download_ide.png)

Download the Arduino IDE from the [official Arduino website](https://www.arduino.cc/en/software). Choose the version that corresponds to your operating system (Windows, macOS, or Linux) and follow the installation instructions provided in this [guide](https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing/).

---
## Installing the ESP32 Board in Arduino IDE

### Step 1: Open the Arduino IDE

### Step 2: Boards Manager

![Boards Manager](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Arduino_IDE_for_ESP32/boards_manager.png)

Click on the **Boards Manager** icon on the side menu.

### Step 3: Install ESP32 Board

![Install ESP32 Board](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Arduino_IDE_for_ESP32/install_esp32.png)

Search for "ESP32" in the search bar. Click on the **Install** button next to the "esp32 by Espressif Systems" entry.

### Step 4: Choose the ESP32 Board

![Choose ESP32 Board](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Arduino_IDE_for_ESP32/choose_esp32_board.png)

After installation, go to **Tools > Board > esp32** and select the specific ESP32 board you are using (the "UM PROS3" is used in this tutorial).

### Step 5: Select the Port

![Select Port](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Arduino_IDE_for_ESP32/select_port.png)

Before uploading any code, make sure your ESP32 board is connected to your computer via USB. Then, go to **Tools > Port** and select the port that corresponds to your ESP32 board (COM5 in this example). If you are unsure which port to select, you can check the available ports before and after plugging in your ESP32 board to identify the correct one.

### Step 6: Hello World Example

Paste the following code into the Arduino IDE:

```arduino
void setup() {
  Serial.begin(115200);
  Serial.println("Hello World from ESP32!");
}

void loop() {

}
```

### Step 7: Upload the Code

![Hello World Upload](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Arduino_IDE_for_ESP32/hello_world.png)

Click the **Upload** button (right arrow icon) to compile and upload the code to your ESP32 board. Wait for the upload process to complete.

### Step 8: Open Serial Monitor

![Serial Monitor Button](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/Arduino_IDE_for_ESP32/serial_monitor_button.png)

Click on the **Serial Monitor** button (magnifying glass icon) in the top right corner of the Arduino IDE. Ensure that the baud rate is set to **115200**. If the upload was successful, you should see the message "Hello World from ESP32!" printed in the Serial Monitor. If not, try pressing the **Reset** button on your ESP32 board to restart it and check the Serial Monitor again.