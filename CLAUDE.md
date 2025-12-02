# CLAUDE.md - AI Assistant Development Guide

This document provides comprehensive guidance for AI assistants working with the Automatic Water Pumping System codebase.

## Project Overview

**Project Type:** Embedded Systems / IoT Control System
**Domain:** Water Level Automation
**Platform:** Arduino + MATLAB
**Institution:** Yangon Technological University (ME-41032)
**Team:** Group 8 (5 members)
**Year:** 2018 (reconstructed for portfolio)

This is a university group project implementing an automatic water level control system using ultrasonic sensors and relay-controlled pumps. The system maintains water levels between configurable thresholds using hysteresis control logic.

## Repository Structure

```
automatic-water-pumping-system/
├── CLAUDE.md                    # This file - AI assistant guide
├── README.md                    # User-facing project documentation
├── arduino/
│   └── water_pump_control.ino  # Main Arduino control firmware
├── matlab/
│   └── system_simulation.m     # MATLAB simulation & analysis
└── images/
    └── preview.webp            # System preview image
```

### Notable Absence
- No `documentation/` directory exists (despite being mentioned in README.md)
- No circuit diagrams or presentation PDFs are present in the repository
- These were likely physical documents not digitized

## Codebase Architecture

### 1. Arduino Firmware (`arduino/water_pump_control.ino`)

**Purpose:** Real-time embedded control system for water pump automation

**Architecture Pattern:** Event-driven loop with timed sampling

**Key Components:**
- **Sensor Interface:** HC-SR04 ultrasonic distance sensor
- **Actuator Control:** 5V relay module for pump switching
- **Control Logic:** Hysteresis-based state machine
- **Monitoring:** Serial output for real-time debugging

**Pin Configuration:**
```cpp
trigPin = 2     // Ultrasonic sensor trigger (OUTPUT)
echoPin = 3     // Ultrasonic sensor echo (INPUT)
relayPin = 8    // Relay control signal (OUTPUT)
ledPin = 13     // Status LED indicator (OUTPUT)
```

**Control Parameters:**
```cpp
tankHeight = 20.0 cm          // Physical tank dimension
lowerThreshold = 6.0 cm       // Pump ON trigger
upperThreshold = 15.0 cm      // Pump OFF trigger
readingInterval = 500 ms      // Sensor sampling rate
maxDistance = 400.0 cm        // Sensor validity range
```

**State Machine:**
```
State: PUMP_OFF
  └─> waterLevel <= 6cm → PUMP_ON

State: PUMP_ON
  └─> waterLevel >= 15cm → PUMP_OFF
```

**Core Functions:**

1. `measureDistance()` - Ultrasonic sensor interface
   - Sends 10μs trigger pulse
   - Measures echo duration
   - Converts to distance using speed of sound (340 m/s)
   - Returns distance in centimeters

2. `controlPump()` - Hysteresis control logic
   - Implements two-state controller with 9cm dead band
   - Prevents rapid on/off cycling (pump chattering)
   - Updates relay and LED states

3. `displayStatus()` - Serial monitoring output
   - Shows distance, water level, pump status
   - Provides human-readable state labels

**Error Handling:**
- Invalid distance readings (< 0 or > maxDistance) are rejected
- Water level clamped to [0, tankHeight] range
- Sensor errors logged to serial output

### 2. MATLAB Simulation (`matlab/system_simulation.m`)

**Purpose:** System modeling, performance analysis, and validation

**Simulation Type:** Discrete-time numerical simulation

**Key Features:**
- Matches Arduino control logic exactly for validation
- Models pump flow rate and water usage
- Includes sensor error analysis (±3cm accuracy)
- Generates performance plots and statistics

**Simulation Parameters:**
```matlab
tankHeight = 20 cm          // Matches hardware
lowerThreshold = 6 cm       // Matches Arduino
upperThreshold = 15 cm      // Matches Arduino
pumpFlowRate = 5 cm/min    // Pump capacity
usageRate = 1 cm/min       // Water consumption
dt = 0.1 min               // Time step
simulationTime = 30 min    // Duration
```

**Outputs:**
1. Three-panel plot:
   - Water level vs time with threshold bands
   - Pump status (binary on/off)
   - Ultrasonic sensor distance readings

2. Performance metrics:
   - Pump duty cycle percentage
   - Number of pump cycles
   - Average water level
   - Time in control range

3. Error analysis:
   - Sensor noise simulation (±3cm)
   - Impact visualization

## Development Workflows

### For Arduino Development

**Setup Requirements:**
- Arduino IDE installed
- USB cable for Arduino Uno
- Serial Monitor for debugging

**Upload Workflow:**
1. Open `arduino/water_pump_control.ino` in Arduino IDE
2. Select Board: Arduino Uno
3. Select appropriate COM port
4. Verify/Compile code
5. Upload to board
6. Open Serial Monitor (9600 baud) to view output

**Testing Procedure:**
1. Monitor serial output for sensor readings
2. Verify pump activates at lower threshold (6cm)
3. Verify pump deactivates at upper threshold (15cm)
4. Check for sensor errors or invalid readings
5. Observe hysteresis behavior (no rapid cycling)

### For MATLAB Simulation

**Requirements:**
- MATLAB R2016a or later (based on syntax)
- No additional toolboxes required

**Execution Workflow:**
1. Open `matlab/system_simulation.m` in MATLAB
2. Run script (F5 or "Run" button)
3. Observe console output for statistics
4. Review generated plots
5. Inspect `simulationResults` structure for data

**Validation Approach:**
- Compare simulation behavior with actual hardware
- Verify control thresholds match
- Check pump cycling frequency
- Analyze sensor error impact

## Key Conventions

### Naming Conventions

**Variables:**
- camelCase for local variables: `waterLevel`, `pumpStatus`
- Descriptive names preferred over abbreviations
- Units included in comments: `// in cm`, `// in minutes`

**Constants:**
- camelCase with `const` qualifier in Arduino
- ALL_CAPS in MATLAB comments for emphasis
- Physical parameters grouped together

**Functions:**
- Verb-noun pattern: `measureDistance()`, `controlPump()`
- Action-oriented names

### Code Style

**Arduino (.ino):**
- Opening braces on same line
- 2-space indentation
- Inline comments for complex logic
- Serial.println() for debugging output
- Pin definitions at top of file

**MATLAB (.m):**
- Section headers with `%%`
- Verbose fprintf() statements for clarity
- subplot() for multi-panel figures
- Structure for data export

### Comments

**Documentation Level:** Educational
- Extensive comments explain "why" not just "what"
- Project context included (course code, group number)
- Formula explanations provided
- Interview preparation notes included

**Comment Style:**
- Arduino: `//` for single-line, block comments for sections
- MATLAB: `%` for single-line, `%%` for sections

### Hardware Assumptions

**Critical Constraints:**
- Tank height is fixed at 20cm (demo system)
- Sensor has ±3cm accuracy limitation
- Relay module is active-HIGH (HIGH = pump ON)
- System runs continuously (no sleep modes)

## File-by-File Guide

### arduino/water_pump_control.ino

**Lines 1-14:** Header and pin definitions
- Project identification
- Pin assignments for sensor, relay, LED

**Lines 12-22:** System parameters and variables
- Physical constants (tank height, thresholds)
- Runtime variables (distance, waterLevel, pumpStatus)
- Timing control (readingInterval)

**Lines 24-43:** setup() function
- Serial initialization (9600 baud)
- Pin mode configuration
- Initial state (pump OFF)
- Startup banner with system parameters

**Lines 45-72:** loop() function
- Non-blocking timing (millis() comparison)
- Sensor reading
- Water level calculation
- Control logic invocation
- Error handling for invalid readings

**Lines 74-93:** measureDistance() function
- Ultrasonic sensor protocol implementation
- 10μs trigger pulse
- pulseIn() for echo measurement
- Distance formula: (duration × 0.034) / 2

**Lines 95-111:** controlPump() function
- Hysteresis control state machine
- Relay and LED control
- Status logging to serial

**Lines 113-129:** displayStatus() function
- Formatted serial output
- Real-time monitoring
- State labels (LOW/HIGH/NORMAL)

### matlab/system_simulation.m

**Lines 1-14:** Header and parameters
- Project identification
- System constants matching Arduino
- Simulation configuration

**Lines 16-24:** Variable initialization
- Time array creation
- Preallocated arrays for performance
- Initial conditions

**Lines 26-71:** Simulation loop
- Discrete-time integration
- Control logic (mirrors Arduino)
- Water level physics model
- Sensor reading calculation

**Lines 73-89:** Performance analysis
- Statistical calculations
- Duty cycle computation
- Range verification

**Lines 91-131:** Main plotting
- Three-panel visualization
- Threshold overlays
- Legend and labels

**Lines 133-158:** Error analysis
- Sensor noise simulation
- Noisy measurement visualization
- Impact assessment

**Lines 160-182:** Summary and data export
- Interview preparation summary
- Structure export for further analysis

## Critical Variables

### Water Level Calculation

**Formula:** `waterLevel = tankHeight - distance`

**Reasoning:**
- Ultrasonic sensor measures distance from top of tank to water surface
- Subtracting from tank height gives water depth from bottom
- This is the control variable

**Validation:**
- `distance = 14cm` → `waterLevel = 20-14 = 6cm` (LOW)
- `distance = 5cm` → `waterLevel = 20-5 = 15cm` (HIGH)

### Hysteresis Band

**Dead Band:** 9cm (15cm - 6cm)

**Purpose:** Prevents rapid switching when water level hovers near a single threshold

**Behavior:**
- Pump turns ON at 6cm
- Pump stays ON until 15cm (even if above 6cm)
- Pump turns OFF at 15cm
- Pump stays OFF until 6cm (even if below 15cm)

## Common Tasks for AI Assistants

### 1. Adjusting Control Thresholds

**Files to modify:**
- `arduino/water_pump_control.ino` - Lines 13-14
- `matlab/system_simulation.m` - Lines 9-10

**Consistency requirement:** Both files must match for validation

**Example:**
```cpp
// Arduino
const float lowerThreshold = 8.0;  // Changed from 6.0
const float upperThreshold = 17.0; // Changed from 15.0
```

```matlab
% MATLAB
lowerThreshold = 8;     % Changed from 6
upperThreshold = 17;    % Changed from 15
```

### 2. Changing Sensor Sampling Rate

**File:** `arduino/water_pump_control.ino` - Line 22

**Constraint:** Must be > 60ms (ultrasonic sensor refresh time)

**Example:**
```cpp
const unsigned long readingInterval = 1000; // 1 second instead of 0.5
```

### 3. Adding New Sensors

**Considerations:**
- Pin availability (Arduino Uno has limited I/O)
- Update pin definitions section
- Add measurement function
- Integrate into control logic
- Update MATLAB model for validation

### 4. Implementing Data Logging

**Arduino approach:**
- Add SD card module
- Include SD library
- Write CSV format
- Timestamp each entry

**MATLAB approach:**
- Already exports `simulationResults` structure
- Can save to .mat file or export to CSV

### 5. Debugging Sensor Issues

**Common problems:**
1. Invalid readings (> 400cm or < 0cm)
   - Check wiring (Trig/Echo pins)
   - Verify 5V power supply
   - Check for obstacles in sensor path

2. Erratic readings
   - Add median filtering
   - Increase sampling and average
   - Check for electrical noise

3. No readings
   - Verify pulseIn() timeout (default 1 second)
   - Check Serial Monitor at 9600 baud
   - Test sensor with example sketch

## Testing Guidelines

### Unit Testing (Arduino)

**Sensor Test:**
```cpp
// Temporarily add to loop():
Serial.print("Raw distance: ");
Serial.println(measureDistance());
delay(500);
```

**Relay Test:**
```cpp
// In setup(), add manual control:
digitalWrite(relayPin, HIGH);
delay(2000);
digitalWrite(relayPin, LOW);
delay(2000);
```

### Integration Testing

1. Fill tank to various levels
2. Verify thresholds trigger correctly
3. Measure actual pump cycles
4. Compare with MATLAB predictions

### Validation Testing

1. Run MATLAB simulation with known parameters
2. Record actual hardware behavior
3. Compare pump cycle counts
4. Verify water level ranges match

## Safety Considerations

**Electrical Safety:**
- Relay module isolates high-voltage pump from Arduino
- Never connect pump directly to Arduino pins
- Ensure proper grounding

**Water Safety:**
- Sensor must be mounted above max water level
- Acrylic tank is transparent for monitoring
- Emergency manual shutoff required

**Code Safety:**
- No division by zero in distance calculation
- Water level clamping prevents overflow
- Invalid readings rejected before control logic

## Known Limitations

1. **Sensor Accuracy:** ±3cm error documented in project
2. **Single Tank:** No multi-tank support
3. **No Networking:** Standalone system, no remote monitoring
4. **Fixed Thresholds:** No adaptive control or learning
5. **Demo Scale:** 20cm tank is not industrial scale
6. **No Flow Meter:** Assumes constant pump rate
7. **No Alarms:** Silent failures possible

## Future Enhancement Ideas

Based on README.md suggestions:

1. **Wi-Fi Module (ESP8266/ESP32):**
   - Replace Arduino Uno or add as shield
   - Enable remote monitoring via web interface
   - MQTT for IoT cloud integration

2. **Mobile App:**
   - Blynk library for quick prototyping
   - Custom Android/iOS app
   - Real-time notifications

3. **Multiple Tanks:**
   - Array of sensor objects
   - Individual pump control
   - Master/slave configuration

4. **Flow Rate Control:**
   - PWM for variable pump speed
   - PID controller instead of on/off
   - Flow sensor feedback

5. **Data Logging:**
   - SD card module
   - RTC for timestamps
   - CSV export for analysis

## Git Workflow

**Current Branch:** `claude/claude-md-mioboy21aaccoukf-0149wAWXtVhwgM1NmbqXwoyp`

**Branch Naming Convention:** `claude/<session-id>`

**Commit Guidelines:**
- Descriptive messages in present tense
- Reference issue numbers if applicable
- Group related changes in single commit

**Push Requirements:**
- Always push to designated Claude branch
- Use `git push -u origin <branch-name>`
- Branch must start with `claude/` and end with session ID

## AI Assistant Best Practices

### When Modifying Code

1. **Read First:** Always read files before suggesting changes
2. **Consistency:** Keep Arduino and MATLAB in sync
3. **Test Impact:** Consider hardware implications
4. **Document Changes:** Update comments and this file
5. **Validate:** Run MATLAB simulation after Arduino changes

### When Answering Questions

1. **Context:** This is a student project, not production code
2. **Scope:** 2018 technology, demo-scale system
3. **Education:** Explain concepts, don't just give code
4. **Safety:** Mention electrical/water safety when relevant

### When Suggesting Improvements

1. **Scale-Appropriate:** Keep suggestions realistic for demo system
2. **Cost-Conscious:** University budget constraints
3. **Learning-Focused:** Educational value over optimization
4. **Backward-Compatible:** Don't break existing functionality

### When Debugging

1. **Serial Monitor:** Primary debugging tool
2. **MATLAB Validation:** Use simulation to verify logic
3. **Hardware-First:** Assume code is correct, check wiring
4. **Incremental:** Test one change at a time

## Technical Reference

### Arduino Timing

- `delay()`: Blocking, avoid in main loop
- `millis()`: Non-blocking timing (used in this project)
- `delayMicroseconds()`: For ultrasonic pulse timing

### Ultrasonic Sensor Physics

**Speed of Sound:** 340 m/s = 0.034 cm/μs
**Round Trip:** Sound travels to water and back
**Formula:** `distance = (duration × 0.034) / 2`

**Temperature Effect:** Speed of sound varies with temperature
- Not compensated in this project
- ±3cm error margin accounts for this

### Relay Control

**Active HIGH Configuration:**
- `digitalWrite(relayPin, HIGH)` → Relay ON → Pump ON
- `digitalWrite(relayPin, LOW)` → Relay OFF → Pump OFF

**Alternative:** Some relays are active LOW (invert logic)

## Glossary

- **Hysteresis:** Control strategy with different on/off thresholds
- **Ultrasonic Sensor:** Distance measurement via sound waves
- **Relay:** Electrically controlled switch for high-power loads
- **Duty Cycle:** Percentage of time pump is ON
- **Dead Band:** Range between control thresholds
- **Chattering:** Rapid on/off switching (undesirable)

## Resources

**Arduino Documentation:**
- pinMode(): https://www.arduino.cc/reference/en/language/functions/digital-io/pinmode/
- digitalWrite(): https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/
- pulseIn(): https://www.arduino.cc/reference/en/language/functions/advanced-io/pulsein/

**HC-SR04 Datasheet:**
- Working voltage: 5V DC
- Range: 2cm - 400cm
- Accuracy: ±3mm (specification) / ±3cm (project documentation)
- Measuring angle: 15°

**MATLAB Documentation:**
- subplot(): Multiple plots in figure
- plot(): 2D line plotting
- fprintf(): Formatted text output

## Changelog

**2025-12-02:** Initial CLAUDE.md creation
- Comprehensive codebase analysis
- Development workflow documentation
- AI assistant guidelines established

---

**Document Version:** 1.0
**Last Updated:** 2025-12-02
**Maintained By:** AI Assistant (Claude)
**For:** Automatic Water Pumping System Project
