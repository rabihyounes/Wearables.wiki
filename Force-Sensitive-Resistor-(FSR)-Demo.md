# Force Sensitive Resistor (FSR) Demo

## Contents
- [Principles of FSR](#principles-of-fsr)
- [Wiring](#wiring)
- [Code](#code)
- [Testing](#testing)
- [Other Voltage Dividers](#other-voltage-dividers)

---

## Principles of FSR

A Force Sensitive Resistor (FSR) is a type of sensor/material that changes its resistance based on the amount of force or pressure applied to it. The resistance decreases as more pressure is applied. To measure how much force is being applied, we can use a voltage divider circuit, where the FSR is conneccted in series with a resistor. By measuring the voltage across the fixed reisistor, we can determine what the resistance of the FSR was, and use that information to calculate what the force applied was.

![FSR Circuit](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/FSR_Demo/fsr_circuit.png)
In this schematic, we supply 3.3V from the MCU to the resistors that are connected in series. At the node between the FSR and the 10K $\Omega$ resistor, we connect the MCU's analog-to-digital converter (ADC) pin to measure the voltage across the fixed resistor. The measurable input voltage range depends on the specific ESP32 MCU and its ADC attenuation configuration. 

![FSR Force to Resistance](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/FSR_Demo/fsr_force_to_resistance.png)
This graph shows the relationship between the force applied to the FSR and its resistance. The resistance decreases as more force is applied, which results in a lower voltage reading at the ADC pin. We can get the resistance of the FSR by using the voltage divider equation: 
$\frac{V_{ADC}}{V_{in}} = \frac{R_{fixed}}{R_{fixed} + R_{FSR}}$

When there is no force applied, the FSR would have a high resistance, resulting in a voltage reading at $V_{ADC}$ close to 0. We can then use the resistance value to calculate the force applied using the graph above.

---

## Wiring
![Circuit Sketch](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/FSR_Demo/circuit_sketch.png)
![Circuit Front](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/FSR_Demo/circuit_front.png)
![Circuit Back](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/FSR_Demo/circuit_back.png)

1. Connect the voltage supply pin (3.3V) from the MCU to the red power rail of the breadboard with a wire (preferably red). Then, connect the ground pin (GND, -) from the MCU to the blue ground rail of the breadboard with a wire (preferably black). These make all the holes of the red power rail 3.3V (or whatever voltage the MCU is supplying) and all the holes of the blue ground rail 0V (GND).

2. Connect the ends of the FSR to one terminal strip each on the breadboard. Use a wire to connect one end of the FSR to the red power rail. 
> **Note**
> Each hole in a terminal strip (row of holes) is connected to each other, meaning it would be a single node on the circuit.

3. Connect one end of the 10K $\Omega$ resistor to the other end of the FSR. Then, connect the other end of the resistor to the blue ground rail.

4. Connect a wire from the node between the FSR and the resistor to the ADC pin of the MCU. This will allow the MCU to measure the voltage at that node.
> **Note**
> Check which pins on your MCU have ADC capabilities.

---

## Code

```arduino
#define ADC_PIN 1

void setup() {
  Serial.begin(115200);
  pinMode(ADC_PIN, INPUT);
}

unsigned long previousMillis = 0;
const unsigned long INTERVAL = 100;

void loop() {
  unsigned long currentMillis = millis();
  int raw, mv;

  if (currentMillis - previousMillis >= INTERVAL) {
    previousMillis = currentMillis;

    raw = analogRead(ADC_PIN);
    mv  = analogReadMilliVolts(ADC_PIN);
    Serial.printf("ADC: %d   Voltage: %.3f V\n", raw, mv / 1000.0);
    Serial.println(mv);
  }  
}

```
### Explanation of the code:
- `void setup()` is the function that runs once when the MCU is powered on or reset. The `Serial.begin(115200)` initializes the serial communication at a baud rate of 115200. The `pinMode(ADC_PIN, INPUT)` sets the ADC pin as an input pin.
- `void loop()` is the function that runs repeatedly after the setup. Every 100 milliseconds, the `raw` variable stores the ADC value read from the ADC pin (which would be a number between 0 and 4095 for a 12-bit ADC). The `mv` variable stores the voltage in millivolts read from the ADC pin. We defined the ADC pin as 1 at the beginning of the code.
- We use `previousMillis` and `currentMillis` to keep track of time and ensure that the readings are taken at regular intervals (every 100 milliseconds in this case). The function `millis()` returns the number of milliseconds since the program started running, which we use here as a timestamp to determine when to take the next reading.
> **Note**
> The `analogReadMilliVolts()` function is specific to the ESP32 and may not be available on other MCUs. If you are using a different MCU, you may need to calculate the voltage manually using the ADC value and the reference voltage of your MCU.

---

## Testing

![Serial Plotter Button](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/FSR_Demo/serial_plotter_button.png)
![Serial Plotter](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/FSR_Demo/serial_plotter.png)
1. Upload the code to your MCU using the Arduino IDE. To see how to upload code to your MCU, refer to the [Arduino IDE for ESP32 guide](https://github.com/Yi-ChyunWong/Wearables/wiki/Arduino-IDE-for-ESP32). You can check the print statements in the Serial Monitor to see the ADC values and voltage readings. Alternatively, you can use the Serial Plotter to visualize the voltage readings. The voltage readings plotted in the Serial Plotter is the `mv` variable, which is the voltage in millivolts read from the ADC pin.

![Test FSR](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/FSR_Demo/test_fsr.png)
![Test FSR Plot](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/FSR_Demo/test_fsr_plot.png)
2. Test the FSR by pinching it between you fingers and applying different amounts of force. You should see the voltage readings change in response to the force applied. The more force you apply, the higher the voltage reading will be, indicating that the resistance of the FSR is decreasing. 

---

## Other Voltage Dividers

![Photoresistor](https://raw.githubusercontent.com/Yi-ChyunWong/Wearables/main/images/FSR_Demo/photoresistor.png)

For other resistive sensors, such as a photoresistor, we can use the same voltage divider circuit, replacing the FSR with the resistive sensor, and measure the voltage across the fixed resistor to determine the resistance of the sensor. Remember to check the datasheet of the sensor to understand how to interpret the resistance readings and convert them to meaningful values.