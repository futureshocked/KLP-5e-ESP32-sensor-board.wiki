For the Li-po charging IC, there are various options. For example, the MCP73871 and the TP4056 can be considered. I decided to go with the MCP73871 because it is a better suit for a microcontroller project, however it a bit more complicated and expensive.  Here is a comparison:

**Main Differences Between the MCP73871 and the TP4056 Charging ICs**

When designing a LiPo battery charging circuit for your IoT board, choosing the right charging IC is crucial. The **MCP73871** and the **TP4056** are both popular choices, but they have significant differences in features, capabilities, and applications. Below is a comprehensive comparison of the two ICs to help you understand their main differences and select the one that best fits your project requirements.

---

### **1. Power-Path Management (Load Sharing)**

#### **MCP73871**

- **Integrated Power-Path Management**: The MCP73871 includes built-in power-path management, allowing simultaneous charging of the battery and powering of the system load from the input source (e.g., USB). It seamlessly switches between external power and battery power without interruption to the system operation.

#### **TP4056**

- **No Native Power-Path Management**: The TP4056 does not have built-in power-path management. It is primarily designed to charge a LiPo battery but cannot natively manage system load while charging. To achieve similar functionality, additional circuitry (e.g., a load-sharing circuit with a P-MOSFET) is required.

---

### **2. Charging Current and Configuration**

#### **MCP73871**

- **Programmable Charging Current**: Supports charging currents up to **1.8 A**. The charge current is set using external resistors on the PROG1 and PROG2 pins, allowing for precise control.
- **Termination Current**: Programmable termination current for end-of-charge detection.

#### **TP4056**

- **Fixed Charging Current**: Supports charging currents up to **1 A**. The charge current is set using a single resistor connected to the PROG pin.
- **Simpler Configuration**: Fewer options for configuring charging parameters compared to the MCP73871.

---

### **3. Operating Modes and Features**

#### **MCP73871**

- **Multiple Operating Modes**:
  - **USB and AC Adapter Support**: Can accept power from USB ports or higher-current AC adapters.
  - **Thermal Regulation**: Adjusts charging current to prevent overheating.
  - **Safety Timers**: Includes programmable safety timers to prevent overcharging.
- **Status Indicators**:
  - Provides status outputs (PG, STAT1, STAT2) for power good and charging status indications.
- **Voltage Regulation**:
  - Provides regulated system voltage (SYSOUT) when powered from the battery or external source.

#### **TP4056**

- **Basic Charging Functionality**:
  - Primarily designed for charging single-cell LiPo batteries from a USB source.
- **Thermal Protection**:
  - Includes thermal regulation by reducing charging current during high temperature.
- **Status Indicators**:
  - Provides charge status output (CHRG) for indicating charging state.
- **No Built-In Voltage Regulation**:
  - Does not provide regulated output voltage for system load.

---

### **4. Complexity and Design Considerations**

#### **MCP73871**

- **Complexity**:
  - More complex IC with additional pins and features.
  - Requires careful PCB layout to manage thermal performance and stability.
- **Design Effort**:
  - May require more time to understand and implement all features effectively.
- **Flexibility**:
  - Offers greater flexibility for advanced power management needs.

#### **TP4056**

- **Simplicity**:
  - Simpler design with fewer external components.
  - Easy to implement for basic charging needs.
- **Design Effort**:
  - Quick to set up, making it suitable for hobbyist projects and rapid prototyping.
- **Limitations**:
  - Requires additional circuitry for power-path management if system operation during charging is needed.

---

### **5. Package and Assembly**

#### **MCP73871**

- **Package Options**:
  - Available in **QFN-16** and **TSSOP-16** packages.
  - **Hand Soldering**: QFN packages can be challenging to hand-solder due to the lack of leads and thermal pad requirements.

#### **TP4056**

- **Package Options**:
  - Commonly available in **SOP-8** package with exposed pads.
  - **Hand Soldering**: Easier to hand-solder, making it suitable for DIY projects.

---

### **6. Cost and Availability**

#### **MCP73871**

- **Cost**:
  - Generally more expensive due to advanced features.
- **Availability**:
  - Widely available from major electronic component suppliers.

#### **TP4056**

- **Cost**:
  - Low-cost solution, making it attractive for budget-sensitive projects.
- **Availability**:
  - Extremely popular and widely available, including from hobbyist and retail sources.

---

### **7. Typical Applications**

#### **MCP73871**

- **Advanced Applications**:
  - Devices requiring uninterrupted operation during charging (e.g., IoT devices, portable electronics).
  - Systems needing intelligent power management and higher charging currents.
- **Commercial Products**:
  - Suitable for products where reliability and robust power management are critical.

#### **TP4056**

- **Basic Charging Needs**:
  - Simple battery charging applications without the need for simultaneous system operation.
  - DIY projects, hobbyist applications, and educational purposes.
- **Additional Circuits**:
  - Often used with added load-sharing circuits for more advanced functionality.

---

### **8. Technical Specifications Comparison**

| Feature                      | **MCP73871**                            | **TP4056**                             |
|------------------------------|-----------------------------------------|----------------------------------------|
| **Charging Current**         | Up to 1.8 A (programmable)              | Up to 1 A (set by resistor)            |
| **Power-Path Management**    | Yes (built-in)                          | No (requires external circuitry)       |
| **Input Voltage Range**      | 3.75 V to 6 V                           | 4 V to 8 V                             |
| **Operating Temperature**    | -40°C to +85°C                          | -40°C to +85°C                         |
| **Status Outputs**           | PG, STAT1, STAT2 (power and charge)     | CHRG (charging status)                 |
| **Safety Timers**            | Yes (programmable)                      | No                                     |
| **Thermal Regulation**       | Yes                                     | Yes                                    |
| **Package Options**          | QFN-16, TSSOP-16                        | SOP-8                                  |
| **Cost**                     | Higher                                  | Lower                                  |
| **Ease of Use**              | Moderate to complex                     | Simple                                 |
| **Typical Applications**     | Advanced power management systems       | Basic charging circuits                |

---

### **9. Considerations for Your Project**

- **Need for Power-Path Management**:
  - If your IoT board must operate while charging (i.e., powered from USB-C while also charging the battery), the MCP73871 is the more straightforward choice due to its integrated power-path management.
  - With the TP4056, achieving this functionality requires additional components and complexity (e.g., implementing a load-sharing circuit).

- **Design Complexity vs. Simplicity**:
  - The MCP73871 offers more features but requires a more complex design and careful PCB layout.
  - The TP4056 is simpler to implement but offers fewer features and may necessitate additional circuitry for certain functionalities.

- **Cost and Component Availability**:
  - If budget constraints are significant, the TP4056 provides a cost-effective solution.
  - For commercial or critical applications, the reliability and advanced features of the MCP73871 may justify the higher cost.

- **Hand Soldering and Prototyping**:
  - The TP4056's SOP-8 package is easier for hand soldering, making it suitable for prototyping.
  - The MCP73871's QFN package can be challenging to solder without reflow equipment.

---

### **10. Conclusion**

The choice between the MCP73871 and the TP4056 depends on your project's specific requirements:

- **Choose the MCP73871 if**:
  - You need seamless power-path management to allow the system to operate while charging.
  - You require programmable charging parameters and safety features.
  - You're designing a product where advanced power management and reliability are critical.

- **Choose the TP4056 if**:
  - Your project has basic charging needs without simultaneous operation during charging.
  - You prefer a simpler, low-cost solution.
  - You're comfortable adding external circuitry to achieve additional functionalities.
  - Ease of prototyping and hand soldering is important.

**Recommendation**: For your IoT board that requires operation during charging and seamless switching between USB-C power and battery power, the **MCP73871** is the more suitable choice due to its integrated power-path management. While the TP4056 can be used with additional circuitry to achieve similar functionality, it adds complexity and potential points of failure.

---

**Final Notes**:

- **Datasheets**: Always consult the datasheets of both ICs for detailed specifications and application guidelines.
  - [MCP73871 Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/20002090C.pdf)
  - [TP4056 Datasheet](https://www.adafruit.com/datasheets/TP4056.pdf)

- **Design Considerations**: Pay attention to thermal management, component placement, and PCB layout recommendations provided in the datasheets to ensure optimal performance and safety.

- **Testing**: Regardless of the IC chosen, thoroughly test your charging circuit under all expected operating conditions to verify functionality and safety.

By understanding the main differences between the MCP73871 and the TP4056, you can make an informed decision that best suits your project's needs and constraints.


# Design instructions



**Designing the Power Supply Circuit in KiCad**

In this step, you'll design the power supply circuit for your IoT board, which includes:

- **USB-C connector** for power and data input.
- **Voltage regulators** and filtering capacitors for stable power supply.
- **LiPo battery charging circuit** with power-path management for seamless switching between USB-C power and battery power.

Assuming you have a good working knowledge of KiCad, here's how to proceed:

---

### **1. Set Up Your KiCad Project**

- **Create a New Project**: Start KiCad and create a new project for your IoT board design.
- **Schematic Editor**: Open the schematic editor (Eeschema) to begin designing your circuit.

---

### **2. Add the USB-C Connector to the Schematic**

**a. Select a USB-C Connector Symbol**

- **Library Search**: Use KiCad's symbol library to find a USB-C connector symbol. If one isn't available, you may need to download a symbol library that includes USB-C connectors or create a custom symbol.
  - **Example Symbol**: `USB_C_Receptacle_USB2.0` from a community library like `USB_Connectors.pretty`.

**b. Place the USB-C Connector**

- **Placement**: Place the USB-C connector symbol on your schematic.

**c. Identify Key Pins**

- **Important Pins**:
  - **VBUS**: Power input (5V from USB).
  - **GND**: Ground connection.
  - **D+ and D-**: USB data lines.
  - **CC1 and CC2**: Configuration channel pins for power negotiation.

**d. Add Pin Labels**

- **Label Pins**: Ensure that each pin on the connector is properly labeled for clarity.

---

### **3. Incorporate Voltage Regulators and Filtering Capacitors**

**a. Add the Voltage Regulator**

- **Select an LDO Regulator**

  - **Component**: Choose an LDO regulator like the **AMS1117-3.3V**.
  - **Symbol**: Find the symbol in the `Regulator_Linear` library.

- **Place the Regulator**

  - Place the AMS1117 symbol on your schematic.

**b. Connect the Voltage Regulator**

- **Inputs and Outputs**:

  - **VIN**: Connect to the USB-C **VBUS** through protection components.
  - **VOUT**: This will be your main **3.3V** supply rail.
  - **GND**: Connect to the ground net.

**c. Add Filtering Capacitors**

- **Input Capacitor**:

  - **Component**: Use a **10 µF ceramic capacitor** (e.g., package size 0805).
  - **Symbol**: Found in the `Device` library as `C_Small`.
  - **Placement**: Connect between **VIN** and **GND** of the regulator.

- **Output Capacitor**:

  - **Component**: Use a **10 µF ceramic capacitor**.
  - **Placement**: Connect between **VOUT** and **GND**.

- **High-Frequency Bypass Capacitors**:

  - **Component**: Use a **100 nF ceramic capacitor**.
  - **Placement**: Place close to the regulator's input and output for high-frequency noise suppression.

**d. Connect the USB-C VBUS to the Regulator**

- **Protection Components**: Before connecting VBUS directly to VIN of the regulator, add protection components (we'll cover this in a later step).

---

Based on the MCP73871 datasheet, here is the updated **Section 4** for designing the LiPo battery charging circuit with power-path management.

---

### **4. Design the LiPo Battery Charging Circuit with MCP73871**

#### **a. Add the MCP73871 to the Schematic**

1. Add the MCP73871 symbol to your schematic.
2. Ensure the MCP73871 is configured to use its integrated features for system load sharing and power-path management.

---

#### **b. Correct Pin Assignments and Connections**

Refer to **Table 3-1 (Pin Function Table)** in the datasheet:

**1. Power Input (IN, Pins 18 and 19)**

- **Connection**: Connect both IN pins to the USB-C VBUS or wall adapter output.
- **Decoupling**: Add a **10 µF ceramic capacitor** between IN and VSS.
- **Protection**: Add a TVS diode for ESD protection and an optional Schottky diode for reverse voltage protection.
	- Connecting a TVS Diode for ESD Protection
		- **Purpose**:
			- A **TVS (Transient Voltage Suppressor)** diode protects the circuit from voltage spikes, such as ESD (electrostatic discharge) or transient surges.
		- **Placement**:
			- The TVS diode is placed across the power input pins (e.g., **Vin** and **Vss**) to clamp voltage spikes before they reach the sensitive components.
		- **Connection**:
			- **Cathode (Marked End)**:
				- Connect to the **Vin** pin or the power input line (e.g., VBUS from the USB-C connector).
			- **Anode**:
				- Connect to **Vss** (ground).
		- **Key Notes**:
			- Choose a **unidirectional TVS diode** for DC power lines.
			- Select a breakdown voltage slightly above the input voltage (e.g., for a 5V input, use a TVS diode with a breakdown voltage of 6V or slightly higher).
			- Example TVS Diodes: **PESD5V0S1UL** (clamps at ~5V for USB applications).
	- Connecting a Schottky Diode for Reverse Voltage Protection
		- **Purpose**:
			- A **Schottky diode** prevents damage to the circuit by blocking current flow when the power supply is connected in reverse.
		- **Placement**:
			- The Schottky diode is placed in series with the power input line (e.g., **Vin**) to ensure current flows in the correct direction only.
		- **Connection**:
			- **Anode**:
				- Connect to the positive power input line (e.g., VBUS from the USB-C connector).
			- **Cathode**:
				- Connect to the **Vin** pin of the MCP73871 or the node after the TVS diode.
		- **Key Notes**:
			- Use a Schottky diode with:
			- **Low forward voltage drop (Vf)**: Minimizes power loss.
			- **Current rating**: At least as high as the maximum input current (e.g., 1A or more).
			- Example Schottky Diodes: **SS14** (1A, Vf ≈ 0.3V), **1N5819** (1A, Vf ≈ 0.45V).

**2. System Output (OUT, Pins 1 and 20)**

- **Connection**: Connect to the **VIN** of your voltage regulator.
- **Decoupling**: Add a **4.7 µF ceramic capacitor** between OUT and VSS.
- **Function**: Powers the system while simultaneously charging the battery.

**3. Battery Connection (VBAT, Pins 14 and 15)**

- **Connection**: Connect to the positive terminal of the LiPo battery.
- **Decoupling**: Add a **4.7 µF ceramic capacitor** between VBAT and VSS.
- **Sense Pin (VBAT_SENSE, Pin 16)**: Connect directly to VBAT for precise voltage regulation.

**4. Charge Current Regulation (PROG1, Pin 13)**

- **Connection**: Connect a resistor (R_PROG1) between PROG1 and VSS.
- **Calculation**: IREG=1000 VRPROG1I_{REG} = \frac{1000\ \text{V}}{R_{PROG1}}
- **Example**: Use a **2 kΩ resistor** for a 500 mA charge current.

**5. USB Port Current Limit (PROG2, Pin 4)**

- **Connection**: Drive PROG2 low for 100 mA or high for 500 mA USB charging.
- **Optional Resistor**: A pull-up resistor may be added for logic control.
	- The **PROG2** pin sets the USB charging current limit:
	    - **Low (0V)**: Limits the USB charging current to **100 mA**.
	    - **High (V<sub>DD</sub>)**: Allows up to **500 mA** charging current.
	- A pull-up resistor connected to **V<sub>DD</sub>** can be used to drive this pin high.
	- Circuit Setup for Pull-Up Resistor
		- **Connect the Resistor**:
		    - Place a pull-up resistor (e.g., **10 kΩ**) between the **PROG2** pin and **V<sub>DD</sub>** (power supply for the IC, typically 5V from USB).
		    - The resistor ensures that the pin defaults to **high** (logical 1) when no other driving circuit is active.
		- **Optional Logic Control** (not implemented):
		    - If dynamic control of the PROG2 pin is required, add a logic signal to pull the pin low when needed:
		        - Use a **NPN transistor** or **N-channel MOSFET** to pull **PROG2** to **GND** when activated.
		        - Drive the transistor's base/gate using an external logic signal or microcontroller GPIO.

**6. Termination Current Regulation (PROG3, Pin 12)**

- **Connection**: Connect a resistor (R_PROG3) between PROG3 and VSS.
- **Calculation**: ITERM=1000 VRPROG3I_{TERM} = \frac{1000\ \text{V}}{R_{PROG3}}
- **Example**: Use a **20 kΩ resistor** for a 50 mA termination current.

**7. Status Indicators (PG, STAT1, STAT2, Pins 6, 7, 8)**

- **PG (Pin 6)**: Open-drain output; connect to an LED and resistor for power-good indication.
- **STAT1 (Pin 8) and STAT2 (Pin 7)**: Use LEDs with resistors for charge status indication.

**8. Safety Timer Enable (TE, Pin 9)**

- **Connection**: Pull TE low to enable the internal safety timer, or high to disable it.

**9. Temperature Monitoring (THERM, Pin 5)**

- **Option 1**: Connect a 10 kΩ NTC thermistor and resistors to monitor battery temperature.
- **Option 2**: Use a 10 kΩ fixed resistor to disable temperature monitoring.

**10. Charge Enable (CE, Pin 17)**

- **Connection**: Pull CE high to enable charging or low to disable charging.
- I have enabled charging by pulling this pin high.

**11. Voltage Proportional Charge Control (VPCC, Pin 2)**

- **Option 1**: Connect to IN for default operation.
- **Option 2**: Use a voltage divider for precise VPCC threshold setting.

**12. Ground (VSS, Pins 10, 11, and EP)**

- Connect to the system ground. Ensure the exposed thermal pad (EP) is tied to VSS for heat dissipation.

**13. Input Selection (SEL, Pin 3)**

- **Low (USB)**: Limits current to USB specifications (e.g., 500 mA).
- **High (AC Adapter)**: Allows up to 1.8 A input current.

---

#### **c. Add Decoupling and Filtering Components**

- **IN Pin**: Use a **10 µF capacitor** to stabilize the input power.
- **OUT Pin**: Add a **4.7 µF capacitor** for system load decoupling.
- **VBAT Pin**: Include a **4.7 µF capacitor** for battery stability.
- Use **low-ESR ceramic capacitors** for optimal performance.

---

#### **d. Connect Status LEDs and Pull-Up Resistors**

1. Connect LEDs for **PG**, **STAT1**, and **STAT2** with **1 kΩ resistors** to VDD.
2. Ensure proper polarity and voltage ratings for LEDs.

---

#### **e. Final Checks**

1. **Review Connections**: Verify all pin assignments and connections.
2. **Run ERC**: Check for schematic errors.
3. **Prepare for Layout**: Ensure the schematic matches the physical component footprints.

---

This updated section follows the MCP73871 datasheet, ensuring precise and accurate implementation of its features.

---

### **5. Ensure Seamless Switching Between Power Sources**

**a. Connect SYSOUT to the Voltage Regulator**

- **Connection**:

  - Connect **SYSOUT (Pin 1)** of the MCP73871 to the **VIN** of the AMS1117 voltage regulator.

- **Functionality**:

  - **SYSOUT** provides power to your system, either from the USB-C input or the LiPo battery, with seamless switching managed by the MCP73871.

**b. Add Necessary Decoupling**

- Place decoupling capacitors close to **SYSOUT**:

  - **Component**: **1 µF ceramic capacitor**.
  - **Placement**: Between SYSOUT and GND.

---

### **6. Add Protection Components**

**a. ESD Protection for USB-C VBUS**

- **Component**: TVS diode (e.g., **PESD5V0S1UL**).
- **Connection**: Place between **VBUS** and **GND** to protect against voltage spikes.

**b. Reverse Voltage Protection**

- **Component**: Schottky diode (e.g., **SS14**).
- **Connection**:

  - Anode to **VBUS** (after the ESD diode).
  - Cathode to **VDD (Pin 2)** of the MCP73871.

**c. Overcurrent Protection**

- **Optional Component**: Fuse or polyfuse (e.g., **500 mA resettable fuse**).
- **Connection**: Place in series with **VBUS** before any other components.

---

### **7. Configure the USB-C CC Pins**

**a. CC1 and CC2 Pull-Down Resistors**

- **Components**: Two **5.1 kΩ** resistors.
- **Connection**:

  - Connect **CC1** to GND through a **5.1 kΩ** resistor.
  - Connect **CC2** to GND through another **5.1 kΩ** resistor.

- **Function**: This signals to the USB-C power source that your device is a downstream facing port and requests standard USB power (up to 3A at 5V depending on the source).

---

### **8. Connect the LiPo Battery**

**a. Battery Connector**

- **Component**: 2-pin connector (e.g., JST-PH).
- **Symbol**: Find in the `Connector` library.
- **Connection**:

  - **Positive Terminal**: Connect to **VBAT (Pin 14)** of the MCP73871.
  - **Negative Terminal**: Connect to **GND**.

**b. Battery Protection (Optional)**

- **If the battery doesn't have built-in protection**, consider adding a battery protection IC (e.g., **DW01A** with dual MOSFETs).
- **Connections**: Follow the datasheet to connect between the battery and MCP73871.

---

### **9. Label Nets and Organize the Schematic**

**a. Label Important Nets**

- **Power Nets**:

  - **+5V_USB**: From USB-C **VBUS**.
  - **+3V3**: Output from the AMS1117 regulator.
  - **VBAT**: LiPo battery voltage.

- **Ground Net**: Label as **GND** for consistency.

**b. Use Net Labels**

- Apply net labels to wires to improve readability and aid in layout.

**c. Organize Components**

- **Clean Layout**: Arrange components logically, grouping related parts together.
- **Annotations**: Add text notes or comments if necessary for clarity.

---

### **10. Review and Validate the Schematic**

**a. Electrical Rules Check (ERC)**

- **Run ERC**: Use KiCad's ERC tool to check for errors or warnings.
- **Resolve Issues**: Address any unconnected pins, missing power flags, or other errors.

**b. Double-Check Connections**

- Verify all connections, especially power and ground, to ensure correctness.
- Ensure that decoupling capacitors are placed close to the IC pins they support.

---

### **11. Save and Prepare for Next Steps**

- **Save Your Work**: Regularly save your schematic.
- **Version Control (Optional)**: Use a version control system like Git to track changes.

---

### **Additional Tips**

- **Datasheets**: Refer to the datasheets of the components (MCP73871, AMS1117, USB-C connector) for detailed pin descriptions and application circuits.
- **Symbol Libraries**: If a symbol is not available, consider creating a custom symbol or downloading libraries from trusted sources.
- **Component Values**: Ensure all component values (resistors, capacitors) match the design requirements.

---

### **Example Schematic Snippet**

While I can't provide images, here's a textual representation of the key connections:

**USB-C Connector:**

- **VBUS** → **Fuse** → **Schottky Diode (Anode to VBUS, Cathode to VDD)**
- **VBUS** → **TVS Diode** → **GND**
- **CC1** → **5.1 kΩ Resistor** → **GND**
- **CC2** → **5.1 kΩ Resistor** → **GND**

**MCP73871 Connections:**

- **VDD (Pin 2)** ← From **Schottky Diode Cathode**
- **VBAT (Pin 3)** ← To **Battery Positive Terminal**
- **SYSOUT (Pin 1)** → **VIN of AMS1117 Regulator**
- **GND (Pin 11)** ← **GND Net**
- **PROG1 (Pin 6)** → **2 kΩ Resistor** → **GND**
- **PROG2 (Pin 7)** → **20 kΩ Resistor** → **GND**
- **CE (Pin 10)** → **GND**
- **TE (Pin 9)** → **VDD**

**Voltage Regulator (AMS1117-3.3V):**

- **VIN** ← From **SYSOUT (Pin 1)**
- **VOUT** → **+3V3 Net** (to power ESP32 and peripherals)
- **GND** ← **GND Net**

---

### **Next Steps**

With the power supply circuit designed in the schematic editor, you have completed Lecture 12's requirements. The next steps would be:

- Proceed to integrate the **ESP32-C3-02 SoC** into your schematic.
- Continue adding components as per the course outline, ensuring to review and validate at each step.

---

**Final Notes**

- **Safety Considerations**: Always ensure that the power circuits are designed with safety in mind, including protection components to prevent damage from faults.
- **Testing**: Plan to test the power circuit independently before integrating the entire system.

By following these instructions, you'll have a robust power supply circuit that forms the foundation of your custom IoT board design.