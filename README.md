# ESE5180: IoT Venture

**Team Number: 5**

**Team Name: swag (Super Wireless and Good)**

| Team Member Name  | Email Address                 |
| ----------------- | ----------------------------- |
| Jerry Zhang       | jerryjz@engineering.upenn.edu |
| Jeremy Chung      | ddchung@engineering.upenn.edu |
| Sydney Fitzgerald | sydfitz@engineering.upenn.edu |
| Oscar Qu          | oscarqu@engineering.upenn.edu |

**GitHub Repository URL: [github.com/ese5180/team05-iot-venture](https://github.com/ese5180/team05-iot-venture)**

## 3.2 Concept Development

### Product Function

Spotter is a battery-powered IMU unit built around a XIAO BLE Sense that sits on a gym machine's weight stack, and uses motion to detect whether the machine is in use based on the IMU readings. Each sensor reports over BLE to a central hub in the gym, built on an nRF7002 DK, which forwards each machine's status data to the cloud. Members can see live machine availability before getting to the gym, and gym managers can see per-machine usage over time to determine what machines are in highest demand.

### Target Market & Demographics

1. **Who will be using your product?** Gym-goers and gym facility managers or owners. At Penn, this could be students who go to Pottruck and Penn Recreation managers.
2. **Who will be purchasing your product?** Gym owners and managers looking to improve their members' experience, as well as determine which machines are most in use, without having to spend time periodically walking around the gym.
3. **Where in the world (or space!) would you deploy your product?** On weight-stack machines at university gyms, and other commercial gyms. This product would work at any gym around the world.
4. **How large is the market you’re targeting, in US dollars?**
   IBIS market research says that there are approximately 106,000 commercial gyms and anywhere between 130,000 to 350,000 apartment gyms in the US (we will use a middle ground for apartment gyms, say 250,000). Given that most medium to large size gyms have anywhere between 15 to 30 weight machines, along with a dumbbell rack and 1-4 racks, we assume most gyms have around 25 machines. If each machine is able to support a $50-100 occupancy monitor with a yearly subscription, the total addressable market is around (liberal estimate) $400 million USD with an available subscription service that, if charging around 500 USD for each commercial location, is an additional $53 million USD. Calcs below:
   ![1790534899449](image/README/1790534899449.png)
5. **How much of that market do you expect to capture, in US dollars?**
   Given that many apartment gyms are smaller and tend to be less maintained, they are both less likely to have occupancy monitors or be willing to pay for additional hardware. The 106,000 commercial "gyms" that exist are not necessarily gyms with weights (ie. a gymnastics gym). If only luxury apartments are considered (since they would be more likely to have additional amenities such as this), then our market is multipled by 1/3. Assuming only weight and resistance training gyms, this number drops to around 50% of the original. Thus, 1/3 * 1/2 = 1/6 * original estimate, placing us at around $75 million USD in capturable market.
6. **What competitors are already in the space?**
   Some companies such as Zebra (known for things like grocery store scanners), trakwell.ai, V-COUNT, Foorir, and Trafsys already exist for monitoring foot traffic. However, these solutions often use camera or AI-based systems that exist in doorways to track ingress and egress, not specific machines. If a company wanted an AI-less solution that didn't have cameras (security and privacy risk), our solution solves both of those. Other companies, such as Life Fitness and Matrix, integrate sensors into their own machines that report usage.

### Stakeholders

We are in contact with Penn Recreation/Pottruck Fitness Center as part of our project.

### System-Level Diagrams

1. **Create a device block diagram that details the power architecture, microcontroller, & peripherals.**
   ![1790537134168](image/README/1790537134168.png)
2. **Draw a communication diagram.**
   ![1790536146814](image/README/1790536146814.png)
3. **How will your IoT devices transmit information? From peer to peer in a mesh? Directly to Wi-Fi or a cellular tower?**
   Our IoT devices will communicate locally from each occupancy monitor to distributed hubs and then to a central "location hub." The location hub will be responsible for reporting back status to a global network which can then relay informations to specific gyms or systems for occupancy status. The local transmission will be done via RFID and BLE (most likely, possibly LoRa too). The location hub will need to be connected to WIFI as well for global data.

### Security Requirements Specification

1. Overview
   Spotter works by having multiple links of wireless communication, making it potentially susceptible to security incidents. The most important paths are the BLE communications between the machines and the hub, and then the data link between the hub and the cloud. Our security goals are to prevent incorrect/spoofed occupancy data, unauthorized firmware, and to never allow data to be used to identify a specific person.
2. Definitions, Abbreviations
   Sense unit - refers to the XIAO sense collecting IMU data mounted to the weight stack
   Hub - refers to the nordic gateway that collects the data via BLE, and uploads it using WiFi
3. Functionality

| SEC ID | Requirements                                                                                                                          |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| SEC-01 | Global monitor system in cloud should not "leak" occupancy data from one user to another                                              |
| SEC-02 | Monitors cannot collect information which would identify individuals                                                                  |
| SEC-03 | Sense units shall encrypt their information and authenticate with the hub unit to avoid being tapped spoofed by other devices         |
| SEC-04 | Updates and on/off actions must be sent by the hub location and can only be sent to "enrolled" devices which will be uniquely tagged. |
| SEC-05 | Device credentials shall be located on the encrypted website following location administrator authentication.                         |
| SEC-06 | Enrolling additional advices should require administrator authorization.                                                              |
| SEC-07 | User data can only be accessed with admistrator account and data can be accessed only through this account.                           |

### Hardware Requirements Specification

4.1 Overview
The main hardware components will consist of a 5V power supply, the hub unit (nRF7002 DK), the sense unit (XIAO BLE), and a local battery. The sense unit is responsible for collecting occupancy information and relaying the information wirelessly to the hub unit. The hub unit will then deploy the information to the cloud, from which the end user can access their individual data.

4.2 Definitions, Abbreviations
IMU - Inertial Measurement Unit (we will use the one mounted onto the XIAO Sense)
BLE - Bluetooth Low Energy
DK - Development Kit
4.3 Functionality

| HRS ID | Requirements                                                                                                                        |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| HRS-01 | The sense unit shall be based on the Seeed XIAO Sense with an onboard IMU.                                                          |
| HRS-02 | The IMU shall measure 3-axis acceleration at 15-bit resolution, sufficient enough to detect weight-stack motion of more than 0.05g. |
| HRS-03 | The IMU shall detect motion at a confidence level of 90% or above.                                                                  |
| HRS-04 | The sense unit shall be powered by a battery source that can last for at least 30 days without being charged or replaced.           |
| HRS-05 | The hub shall be based on the nRF7002 DK and connect to 2.4 GHz WiFi.                                                               |
| HRS-06 | The hub shall be able to reach and communicate with all sense units within a 20m range in the same room.                            |

### Software Requirements Specification

3.1 Overview
The sense unit will enable the IMU every 5 seconds and accept a burst of  low resolution readings (for power efficiency) then be shut off again via firmware. When a change of state is detected (occupied -> vacant or vacant -> occupied), a flag is sent over BLE to the central hub containing the binary ooccupied/vacant information. The hub unit then parses this information and responds with a time stamp as an acknowledgement, using the sense unit's unique ID it is enrolled with as a key. Upon receiving the data, the hub unit then aggregates the day's usage by timestamp by machine and then uploads to the cloud as CSV. Then, a user can interact and see a visual interpration of equipment usage.

3.2 Users
Gym members - they will have access to an app that displays machine and overall gym usage with real-time updates
Gym managers - they will configure the sense units, monitor machine health and usage, and use the data collected to make better informed decisions
Spotter developers - they will be able to sent over the air firmware updates via WiFi to improve the app and hub reliability.
3.3 Definitions, Abbreviations
RTOS - Real-Time Operating System
OTAFU - Over-the-air firmware update
MQTT - Lightweight IoT protocol
3.4 Functionality

| SRS ID | Requirements                                                                                                                                                                                                                                     |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| SRS-01 | The sense unit shall ping/poll the IMU every 5 seconds, collecting multiple samples, and performing logic to detect if the machine is being used or not.                                                                                         |
| SRS-02 | The sense unit shall detect when the machine is in use based off IMU readings and send an "occupied" state packet to the hub via BLE. It should then send an "unoccupied" state to the hub when the machine is no longer in use.                 |
| SRS-03 | The sense unit shall periodically update the hub on its battery life and state every 5 minutes.                                                                                                                                                  |
| SRS-04 | The hub shall acknowledge each packet and raise a flag if a communication packet is not received from each hub at least every 5 minutes. It shall forward this data to the cloud and allow the gym managers to see the state of the sense units. |
| SRS-05 | The firmware shall run on Zephyr RTOS, and upload data to the nRF Cloud.                                                                                                                                                                         |
| SRS-06 | The app shall display real-time accurate gym usage data and machine states to the users.                                                                                                                                                         |

## 3.5 Wireless Demo & Secure Firmware Updates

(3.5.1) Draw and describe your bootloading process.

![1793634898366](image/README/1793634898366.png)

Our project uses MCUboot, which interfaces well with Nordic projects. The code is configured in the sysbuild folder, where we specify the signing methods and how the public key gets built. The rest of the booting process is written in the hub's main.c file, where we use MCUboot functions to make sure the image is confirmed, and handling the rest of the logic around it.

Answer the following questions:

* How large is your bootloader?
  * About 39 KB on the hub and 37 KB on the sensors, out of a 64 KB partition on each.
* How large is your existing application code?
  * About 694 KB on the hub, which fills around 74% of its 928 KB slot. The sensor app is much smaller, at about 107 KB.
* Does the bootloader or application code handle the firmware image download?
  * The application code handles the firmware image download, as this can only happen once the app is running on the device. The bootloader has no code that interacts with Wi-Fi. The sensors work the same way, so their app receives the image in chunks that the hub relays over LoRa, and writes it into slot 1.
* What wireless communication is used to download the images to your device? If you have multiple wireless communications at your disposal, why did you choose this method?
  * We are using Wi-Fi using MCUmgr SMP to download images onto our device. Our nordic hub has a shield attached, so the alternative wireless communication protocol is LoRa, but we decided on Wi-Fi for faster data rates, and since the hub is already going to be connected to Wi-Fi in our application. The hub communicates with the different sensor devices using LoRa, so the two protocols are split up based on purpose. The XIAOs don't have Wi-Fi, so sensor images are sent to the hub over Wi-Fi first, and then the hub passes them on to the sensor over LoRa. This takes a few minutes per image.
* Where are the downloaded firmware images stored?
  * Downloaded firmware images are stored in the nordic DK's external SPI flash, at address 0x0. The sensors keep theirs in their internal flash at 0x90000, which lets us leave the XIAO's external flash chip powered down to save battery.
* What features have you enabled to handle firmware update failures? Failures can include, but are not limited to, invalid signatures, faulty code with a valid signature, and corrupted firmware downloads.
  * To protect our hub from firmware attacks, we sign the update images with ECDSA-P256 and check it during the bootloading process using our public key. This ensures that only properly signed updates will ever boot. An incorrectly signed image can still be downloaded, but MCUboot erases it instead of running it. For corrupted or incomplete downloads, we check the image using an SHA-256 hash, to ensure that the contents are the same. To make sure that the update won't crash our code, we have a 2 minute timeout period where the device must connect back to Wi-Fi, or else it reboots without confirming the update and MCUboot swaps back to the original firmware. It also checks that the new code doesn't cause a crash or any hanging (watchdog timeouts) during the testing period.
  * For updates to the sensors, we have a 5 minute trial window for the gym units once they have downloaded a firmware update via LoRa. If the IMU or Radio fail to communicate and pass their benchmark tests in 5 minutes, it will revert from the update tool, and MCUBoot will revert to the previous firmware image.

## 3.6 Fleet Management

Fleet management runs on the nRF7002 DK hub through Memfault (nRF Cloud). The sensors have no internet connection, so the hub reports their status for them. The Memfault project key lives in `firmware/hub/memfault-local.conf`, which is git-ignored; the hub's `CMakeLists.txt` adds it to the build when the file exists.

| Feature                          | How we implemented it                                                                                                                                                                                                                                  |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| OTA management with version info | Each hub build reports a static firmware version (e.g. 1.0.18) and the `spotter-hub` software type. Releases are uploaded to Memfault, and the hub checks for a new release over HTTPS every 60 s, then downloads and trials it as described in 3.5. |
| Coredump collection              | On a crash the hub saves a RAM-backed coredump (8 KB) and resets; the coredump is uploaded on the next successful connection.                                                                                                                          |
| MCU reboot reasons               | Memfault records the reason for each reset. Our code also marks intentional resets before they happen, such as for a firmware update or a software-watchdog timer reset when an OTA download hangs.                                                  |
| Battery SoC / power status       | The hub is wall-powered, so it reports its MCU supply voltage (`hub_vdd_mv`) from the ADC each heartbeat.                                                                                                                                            |
| Zephyr default metrics           | The NCS collector adds stack usage, heap, CPU usage, Wi-Fi connectivity and network statistics.                                                                                                                                                        |
| Critical device information      | Every 60 s heartbeat includes `spotter_sensors_seen`, `spotter_sensors_online` and `spotter_machines_occupied`, counted from the LoRa packets the hub receives.                                                                                  |

![Memfault timeline for the spotter-hub device](image/README/1795996215318.png)

The Memfault timeline above shows the hub's software version, reboots and the 48 metrics it reports.

## 3.7 Closing the Loop: HIL Testing + AI

We used Claude Code as our AI tool, in place of Hapimatic, and set up a closed loop between Claude, the sensor firmware (XIAO nRF52840 Sense + Wio-SX1262, onboard LSM6DS3TR-C IMU) and our test equipment. The scripts in `hil/` let Claude build and flash the XIAO, capture signals with the Saleae Logic 8 (through Logic 2's automation API), read the hub's serial log to confirm LoRa packets arrive, and measure current with a Nordic PPK2. Each tool ends with a pass/fail summary, so Claude can read the hardware's result and decide what to change next. The sensor firmware drives a spare pin (D6) high while it is awake, which gives the Saleae indication of each wake-up and IMU burst. The prompts are listed in [`hil/PROMPTS.md`](https://github.com/ese5180/team05-iot-venture/blob/main/hil/PROMPTS.md).

### Task 1: Peripheral features (`/hil-peripheral`)

We prompted Claude with our requirements: HRS-02 (detect weight-stack motion), HRS-03 (a still machine is never reported occupied), SRS-01 (motion wakes the unit, which samples an IMU burst and goes back to sleep) and SRS-02 (an OCCUPIED packet reaches the hub over LoRa). Claude checked the firmware against them, flashed it, and armed the Saleae on the D6 rising edge and the hub reader at the same time, so one shake of the sensor verified the whole chain.

| Requirement                        | Evidence                                                                                                                | Pass/Fail |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | --------- |
| HRS-02: motion wakes the sensor    | Saleae: 1 wake pulse on D6 after a shake (`hil_results/20261115-170104_saleae_peripheral_2`)                          | Pass      |
| HRS-03: no report while still      | No wake-up or packet while the sensor sat still between shakes                                                          | Pass      |
| SRS-01: burst, then sleep          | Saleae: one D6 pulse of 3094.56 ms, then D6 stays low                                                                   | Pass      |
| SRS-02: OCCUPIED packet to the hub | Hub: OCCUPIED, seq 11, motion 40 mg, RSSI −18 dBm, 0 lost in window (`hil_results/20261115-170104_hub_peripheral_2`) | Pass      |

![Saleae capture of the D6 wake marker](image/README/hil_saleae.png)

The plot above is the D6 marker from the Saleae capture of one shake. D6 goes high when motion wakes the sensor, stays high for 3094.56 ms while it samples the IMU and sends the OCCUPIED packet, then goes low as the sensor goes back to sleep. Exactly one wake pulse in the capture confirms HRS-02 and SRS-01.

### Task 2: Low-power mode (`/hil-lowpower`)

We prompted Claude to cut the energy per motion wake-up (HRS-04: at least 30 days on a 500 mAh LiPo, 80% usable) without breaking motion detection or reporting. Claude tried a shorter IMU burst first, but it saved under 1% and was not kept. The change we kept lowers the LoRa TX power from 14 dBm to 2 dBm (commit `01c5f57`). The hub OCCUPIED check re-ran after the change and passed.

| Metric                        | Before (14 dBm)                        | After (2 dBm)                     |
| ----------------------------- | -------------------------------------- | --------------------------------- |
| Charge per wake (mC)          | 8.298                                  | **6.331** (−24%)           |
| System OFF floor (µA)        | 7.27                                   | 7.2                               |
| TX current peak (mA)          | 84                                     | 46                                |
| Battery days at 650 wakes/day | 239.2                                  | **304.0**                   |
| Max wakes/day for 30 days     | 5,709                                  | **7,483**                   |
| Evidence (`hil_results/`)   | `20261116-125949_ppk2_lp_before_tap` | `20261116-130219_ppk2_lp_txpwr` |

| Before (14 dBm)                                  | After (2 dBm)                                  |
| ------------------------------------------------ | ---------------------------------------------- |
| ![PPK2 before](image/README/hil_ppk2_before.png) | ![PPK2 after](image/README/hil_ppk2_after.png) |

## 3.8 Concept Refinement

(3.8.1) Concept Review & Refresh

Here are the main changes since our first concept:

- **BLE to LoRa:** The machine units now talk to the hub over LoRa instead of BLE. LoRa has longer range and works better in a big gym full of metal weight stacks and phones. Each machine unit has a Wio-SX1262 LoRa module, and the hub has an SX1262 LoRa shield.
- **Checking the motion detector instead of sampling:** Our first design woke the IMU every 5 seconds to take a burst of readings, and the power budget (3.8.2) showed that this used 84% of the battery. We then built a version that stayed in System OFF until the IMU's wake-on-motion interrupt fired, which is the version we measured in 3.7. It used very little power, but it could only ever say "occupied": it couldn't report when a machine was freed, and a quiet machine looked the same as a dead sensor. Our final firmware keeps the IMU's built-in low-power motion detector running, and the sensor sleeps in System ON and reads the detector's latched flag every 5 seconds instead of sampling the IMU itself. It sends OCCUPIED as soon as the weight stack moves, VACANT after 20 seconds without motion, and a heartbeat every 5 minutes, so the dashboard can tell a free machine from a broken sensor.
- **WiFi for OTA & Data**: The Nordic hub communicates via WiFi to Memfault, where it uploads the hub's health data and how many sensors it can see. It also is able to download OTAs via WiFi.
- **nRF Cloud:** We still use nRF Cloud (with Memfault) to manage firmware versions and watch for crashes and device health. The hub also sends Memfault a count of how many sensors are online and how many machines are in use.
- **Our own cloud backend for occupancy data:** Occupancy data goes to a Supabase (Postgres) backend that serves the member app and the manager dashboard, instead of nRF Cloud. Memfault is built for device health, not for per-machine usage history and live availability.
- **Battery:** The machine unit uses a ~500 mAh LiPo battery. A coin cell would not last 30 days or handle the LoRa radio's power needs (see 3.8.2), leading us to swap to a single cell LiPo instead. In our 3.7 testing, one charge lasted about 300 days (see 3.8.2 for how this applies to the final firmware).
- **Business model:** We will plan to sell hardware packages based on how many machine units a gym needs, plus one monthly subscription that costs the same for every gym (see 3.8.5), to allow for continuous profit.

### Description

Spotter is a battery-powered gym machine occupancy sensor built around a Seeed XIAO nRF52840 Sense and a Wio-SX1262 LoRa module. It sits on a gym machine's weight stack and uses the onboard IMU to detect whether the machine is in use. Spotter includes a singular gym-wide hub built on an nRF7002 DK for data processing, over the air firmware updates, and analysis of machine usage data across all machine units in a gym.

### Product Function

Spotter is a battery-powered IMU unit built around a XIAO nRF52840 Sense that sits on a gym machine's weight stack and uses motion to detect whether the machine is in use. Each sensor reports over LoRa to a central hub in the gym, built on an nRF7002 DK with an SX1262 LoRa shield. The hub reviews every machine's status and forwards it to the cloud via WiFi. Members can see live machine availability before getting to the gym, and gym managers can see per-machine usage over time to find which machines are in highest demand. Managers can also use this information for predictive maintenance, servicing machines based on actual usage rather than a fixed schedule. The on-machine unit is magnet-mounted, needs no wiring, and runs for at least 30 days per charge, so it can be installed on existing equipment from any manufacturer.

### Target Market & Demographics

1. **Who will be using your product?** Gym-goers and gym facility managers or owners. At Penn, this could be students who go to Pottruck and Penn Recreation managers.
2. **Who will be purchasing your product?** Gym owners and managers who want to improve their members' experience and find out which machines are most in use, without spending time periodically walking around the gym.
3. **Where in the world (or space!) would you deploy your product?** On weight-stack machines at university gyms and commercial gyms. This product would work at any gym around the world. LoRa radios are regional (915 MHz in the US, 868 MHz in the EU), so international versions would need a different radio SKU, but it would functionally be the same.
4. **How large is the market you’re targeting, in US dollars?**
   We size the market as yearly revenue at our price of $79.99 per location per month.

   - TAM (U.S.): $25.9M per year. This assumes 65% of U.S. fitness facilities have weight-stack machines. At 60% it is $23.9M and at 70% it is $27.9M.
   - SAM (Greater Philadelphia): $628K per year. Of 1,007 gym sites in the region, we assume 65% (655) have weight-stack machines and are eligible.

   ![1796926166162](image/README/1796926166162.png)
5. **How much of that market do you expect to capture, in US dollars?**
   SOM: $183K per year by Year 2, from 145 of the more than 600 gyms in Philadelphia. We start with campus recreation centers and commercial gyms in Philadelphia, where we already have a relationship with Penn Rec, then expand. We project $69K of revenue in Year 1 and $2.6M in Year 5, with 58% of Year 5 revenue coming from subscriptions.
6. **What competitors are already in the space?**

   * TrafSys counts people at the gym entrance. It is simple and proven, but it can't see individual machine usage.
   * OnSight uses wall-mounted radar sensors. It covers the whole floor, including free weights, but its dashboard is built for staff, not members and offers a more complicated solution.
   * GymTwin runs AI on the gym's existing cameras. It needs no new hardware, but cameras raise privacy concerns and it has no member dashboard.
   * Machine makers such as Life Fitness and Matrix build usage sensors into their own machines, so these only work on their own brand.

   Spotter puts a battery sensor on each weight stack of any brand. Both members and managers see live machine status, and it uses no cameras. Its main weakness currently is that it doesn't cover free weights, which some of the competitor options offer.

### Stakeholders

In general, our stakeholders are in two main categories:

- Gym owners/facility managers - use equipment usage data to guide purchases, floor planning, maintenance scheduling, and peak-hour operations
- Gym goers - use live machine availability to save time finding equipment and plan workouts better, and avoid commuting to a gym only to find it completely full

We met with Penn Recreation's Director James Rogers and Associate Director Erik Estrada. They were very interested in Spotter's data and believe it would cut costs for them. They are wary of cameras for member safety and security, so Spotter's camera-free design is a big plus. They want machine usage data to decide which machines to buy next and which to service. They told us the best markets are campus recreation centers and commercial gyms, not apartments or boutique gyms.

### System-Level Diagrams

1. **Create a device block diagram that details the power architecture, microcontroller, & peripherals.**

   ![1794773697176](image/README/1794773697176.png)
   For this refinement of our concept, the local radio uses LoRa, with a Wio-SX1262 module on the sense unit and an SX1262 shield on the hub. The sense unit is powered by a ~500 mAh 3.7 V LiPo, stepped down to 3.3 V by the XIAO's onboard regulator. The hub is powered by a 5 V USB-C supply.
2. **Draw a communication diagram.**

   ![1794773718502](image/README/1794773718502.png)

   For this refinement, the sensor-to-hub link uses point-to-point LoRa, and the hub acts as the LoRa receiver for every machine in the gym. The hub then sends the data to the cloud over Wi-Fi, where it is shown in the app for managers and gym-goers. Signed updates for the hub come back over the same Wi-Fi link, and the hub passes sensor updates on over LoRa. nRF Cloud (Memfault) manages which firmware release each hub runs and collects the hub's diagnostics.
3. **How will your IoT devices transmit information? From peer to peer in a mesh? Directly to Wi-Fi or a cellular tower?**
   Our IoT devices communicate with a central hub rather than in a mesh. Each sense unit transmits directly to the hub over point-to-point LoRa: an OCCUPIED packet when the machine starts moving, a VACANT packet once it has been still for 20 seconds, and a heartbeat every 5 minutes. The hub doesn't acknowledge packets, but the sensor listens briefly after each one in case the hub has a firmware update for it. The hub keeps the latest state and health of every machine and sends them to our cloud backend about every 15 seconds. Firmware updates for the hub arrive over Wi-Fi, the hub passes sensor updates on over LoRa, and device management is handled through nRF Cloud (Memfault).

### Security Requirements Specification

1. Overview
   Spotter has multiple wireless links, which makes it potentially vulnerable to security incidents. The most important paths are the LoRa links between the machines and the hub, and the Wi-Fi link between the Nordic hub and the cloud. Our security goals are to prevent incorrect occupancy data, block unauthorized firmware, and never allow data to be used to identify a specific person.
2. Definitions, Abbreviations
   Sense unit - the XIAO nRF52840 Sense mounted to the weight stack, collecting IMU data
   Hub - the nRF7002 DK at each gym that collects data from sense units over LoRa and forwards it over WiFi
3. Functionality

| SEC ID | Requirements                                                                                                                                                                                                                                       |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SEC-01 | The cloud system shall not "leak" occupancy data from one gym location or account to another.                                                                                                                                                      |
| SEC-02 | Monitors shall not collect information that could identify individuals. Only machine motion state, battery level, and device health are transmitted.                                                                                               |
| SEC-03 | Sense-unit-to-hub LoRa packets shall be encrypted and authenticated (AES-128-CCM) with a per-device key provisioned at enrollment, and shall include a message counter so that replayed or spoofed packets are rejected.                           |
| SEC-04 | Firmware images for the hub (over Wi-Fi) and the sense units (relayed by the hub over LoRa) shall be signed with ECDSA-P256 and verified by MCUboot before boot. Unsigned, corrupted, incomplete, or failing images shall be rejected or reverted. |
| SEC-05 | Configuration and firmware update commands shall only be sent by the hub, and only to "enrolled" devices with unique IDs.                                                                                                                          |
| SEC-06 | Hub credentials (keys) shall be stored in the cloud backend only as a hash, shown once when created, and only be created or revoked by an authenticated location administrator.                                                                    |
| SEC-07 | Enrolling additional devices shall require administrator authorization.                                                                                                                                                                            |
| SEC-08 | Location data can only be accessed with an administrator account. Individual gym goers will only have access to live occupancy data and their own account information.                                                                             |

### Hardware Requirements Specification

4.1 Overview

The main hardware components are the hub unit (nRF7002 DK with an SX1262 LoRa shield, powered by a 5 V USB-C supply) and the sense unit (XIAO nRF52840 Sense with a Wio-SX1262 module, powered by a LiPo battery). The sense unit collects occupancy information and relays it wirelessly to the hub. The hub forwards the information over the gym's Wi-Fi to the cloud, where end users can access their data.

4.2 Definitions, Abbreviations
IMU - Inertial Measurement Unit (we use the LSM6DS3TR-C on the XIAO Sense)
LoRa - Long Range, a sub-GHz spread-spectrum radio modulation

4.3 Functionality

| HRS ID | Requirements                                                                                                                                                                                              |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HRS-01 | The sense unit shall be based on the Seeed XIAO nRF52840 Sense with an onboard IMU.                                                                                                                       |
| HRS-02 | The IMU shall measure 3-axis acceleration at 16-bit resolution (±2 g, 0.061 mg/LSB) and flag weight-stack motion above 0.0625 g, the lowest wake threshold that did not cause false wake-ups in testing. |
| HRS-03 | The IMU's motion detector shall detect weight-stack motion, and a still machine shall never be reported as occupied.                                                                                      |
| HRS-04 | The sense unit shall be powered by a rechargeable LiPo battery (~500 mAh) that lasts at least 30 days without being charged or replaced (an average current of about 0.55 mA or less).                    |
| HRS-05 | The sense unit and hub shall communicate using SX1262 LoRa radios in the US 915 MHz ISM band.                                                                                                             |
| HRS-06 | The hub shall be based on the nRF7002 DK with an SX1262 LoRa shield, powered from a 5 V USB-C supply, with external flash to hold a full firmware image received over Wi-Fi.                              |
| HRS-07 | The hub shall be able to reach and communicate with all sense units within at least a 20 m range in the same room.                                                                                        |
| HRS-08 | Each location shall provide a 2.4 GHz WPA2-Personal Wi-Fi network with internet access within range of the hub (enterprise networks such as AirPennNet are not supported).                                |
| HRS-09 | The sense unit enclosure shall mount to the weight stack with magnets and require no tools or wiring to install.                                                                                          |

### Software Requirements Specification

3.1 Overview

The sense unit sleeps in System ON with the IMU's wake-up detector running. Every 5 seconds it checks whether the detector has latched any motion above 62.5 mg. When the machine starts moving it sends an OCCUPIED packet over LoRa to the hub, and once the machine has been still for 20 seconds it sends a VACANT packet. It also sends a heartbeat every 5 minutes. Each packet holds its device ID, sequence number, firmware version, state, how long it has been in that state, a motion score and its battery voltage. After each packet the sensor listens for 400 ms in case the hub has a firmware update for it. The hub keeps a table of every unit's state, signal strength, battery and lost packets, marks a unit offline after two missed heartbeats, and posts the readings to our cloud backend over Wi-Fi every 15 seconds. The backend stores each report and builds per-machine usage history. Gym goers see a live view of equipment availability, and admins see usage history and device health.

3.2 Users
Gym members - they will have access to an app that displays machine and overall gym usage with real-time updates
Gym managers - they will configure the sense units, monitor machine health and usage, and use the data collected to make better-informed decisions, especially predictive maintenance to optimize upkeep and floor space for high-usage machines
Spotter developers - will be able to send signed firmware updates to the hub over Wi-Fi, and to the sensors through the hub over LoRa, to improve reliability and add features

3.3 Definitions, Abbreviations
RTOS - Real-Time Operating System
FOTA - Firmware over-the-air update
System OFF - the nRF52840's deepest sleep mode, which only a pin interrupt (here, the IMU) or a reset can wake

3.4 Functionality

| SRS ID | Requirements                                                                                                                                                                                                                                                                                                                                  |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SRS-01 | The sense unit shall check the IMU's latched motion detector every 5 s while sleeping in System ON, and measure a motion score when it reports.                                                                                                                                                                                               |
| SRS-02 | The sense unit shall send an OCCUPIED packet to the hub via LoRa within one check (5 s) of motion, and a VACANT packet after a configurable duration of time.                                                                                                                                                                                 |
| SRS-03 | The sense unit shall send a heartbeat packet every 300 s when no motion is detected. Every packet shall carry the unit's device ID, sequence number, firmware version, state, time in that state, motion score and battery voltage.                                                                                                           |
| SRS-04 | The hub shall track the state, signal strength, battery and lost packets of every sense unit, and flag a unit offline after two missed heartbeats (605 s without a packet). It shall forward machine states and device health so gym managers can see every unit.                                                                             |
| SRS-05 | Sense unit and hub firmware shall run on Zephyr RTOS (nRF Connect SDK). The hub shall send occupancy data over Wi-Fi (HTTPS) to the Spotter cloud backend (Supabase). Firmware releases and hub diagnostics (Memfault) shall be managed in nRF Cloud.                                                                                         |
| SRS-06 | The app shall display accurate, real-time gym usage data and machine states to users, with occupancy changes appearing within about 1 minute.                                                                                                                                                                                                 |
| SRS-07 | The hub shall download firmware updates over Wi-Fi (HTTPS) into the MCUboot secondary slot, and only boot images that pass signature verification and the post-update confirmation test. Sense unit updates shall be relayed by the hub over LoRa and confirmed only after a 5-minute trial in which the IMU and radio pass their self-tests. |

(3.8.2) Power Budget

The full power budget is in the [Power Budget tab](https://docs.google.com/spreadsheets/d/13KAYeZ8TzhouDI-z-8Y7XboJbYdYOy4ll6UIVb6_tVg/edit?gid=1001#gid=1001) of our spreadsheet. The hub plugs into the wall through a 5 V USB-C adapter, so battery life only matters for the machine unit, which runs on a single-cell 3.7 V, 500 mAh LiPo. The sheet adds up how much charge each activity uses per day (sleeping, checking the IMU every 5 seconds, sending LoRa packets, and listening for the hub's acknowledgement), then divides the battery's usable capacity by that daily total.

- For our original polling design, the machine unit used about 6.3 mAh/day (0.26 mA average), and 84% of that was the 5-second IMU checks.
- Assuming 80% of the 500 mAh rating is usable, that design lasted about 63 days, about 2x the 30-day requirement in HRS-04. Because the IMU checks dominated, we switched to the IMU's wake-on-motion interrupt (see 3.8.1).
- The hub peaks at about 455 mA, so the 1.2 A USB-C supply has about 2.6x headroom. The hub is wall-powered, so its Wi-Fi and LoRa radios have no battery impact.

These currents are datasheet estimates for the XIAO nRF52840 Sense, LSM6DS3TR-C IMU, and SX1262. We then measured the motion-wake version of the sensor firmware with the PPK2 (3.7): a 7.2 µA sleep floor and 6.3 mC per motion report. At 650 reports per day (about 6 hours of machine use), that averages about 55 µA, or roughly 300 days per charge. We did not repeat the measurement on the final firmware. It sleeps in System ON instead of System OFF, which costs a few extra µA, but it usually sends fewer packets: one per state change plus a heartbeat every 5 minutes (288 a day). We expect its battery life to be in the same range, far above the 30-day requirement (HRS-04).

(3.8.3) Hardware BOM

The full hardware BOM is in the [Hardware BOM tab](https://docs.google.com/spreadsheets/d/13KAYeZ8TzhouDI-z-8Y7XboJbYdYOy4ll6UIVb6_tVg/edit?gid=2071228825#gid=2071228825) of our spreadsheet. Manufacturing and hardware for the starter kit (1 hub, 5 machine units) cost $282.30, and the total cost per kit is $384.90.

(3.8.4) Software BOM

The [Software BOM tab](https://docs.google.com/spreadsheets/d/13KAYeZ8TzhouDI-z-8Y7XboJbYdYOy4ll6UIVb6_tVg/edit?gid=1647301774#gid=1647301774) lists our recurring software and service costs, with nRF Cloud for fleet management, cloud backend and dashboard hosting, and app store accounts. Software costs total about $0.13 per gym per month.

(3.8.5) Financial Model

Spotter makes money from one-time hardware packages plus a recurring per-location subscription. Gyms buy a package based on how many machines they want to monitor. Each package includes one hub. Gyms can add more machine units later in 5-packs.

The [Cost Model tab](https://docs.google.com/spreadsheets/d/13KAYeZ8TzhouDI-z-8Y7XboJbYdYOy4ll6UIVb6_tVg/edit?gid=2020998309#gid=2020998309) shows the full cost model for the starter package, which we would expect to be our most common product sold.

| Package       | Contents               | Price   |
| ------------- | ---------------------- | ------- |
| Starter       | 1 hub, 5 machine units | $539.99 |
| Add-on 5-pack | 5 machine units        | $359    |

Each package is priced at roughly 1.4x its hardware BOM (from the Hardware BOM tab). We keep the up-front price low so gyms can start with a small package, and we make most of our profit from the subscription.

Every location pays one flat subscription of **$79.99 per month ($960 per year)**, regardless of package size. The subscription covers the member-facing live availability app, the manager dashboard with usage history and peak-hour analytics, device health and battery alerts, predictive maintenance alerts, and over-the-air firmware updates. Over 3 years, one location pays $2,880 in subscription fees. With this pricing model, we estimate that in the first year, there will be $69k of revenue, and $2.6 million of revenue in year 5.

## 3.9 Pitch 2

(3.9.1) Pitch 2 slides: [docs.google.com/presentation/d/1iWAF8xqhP1rMNtJjWjb8yri-PrX6Kw1ajTr30hHbDQk/edit?usp=sharing](https://docs.google.com/presentation/d/1iWAF8xqhP1rMNtJjWjb8yri-PrX6Kw1ajTr30hHbDQk/edit?usp=sharing)

(3.9.2) Done

(3.9.3) Done

## 3.10 Stakeholder Meeting

(3.10.1) Done; notes submitted to Gradescope

## 3.11 MVP Demo

(3.11.1) Done

| Topic                                         | How it works                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Wireless protocol selection and usage         | Machine units talk to the hub over  LoRa, settings shared in `firmware/common/spotter_protocol.h`. Each packet carries the device ID, packet counter, occupied state, firm<br />ware version, motion score (how hard it was shaking, in mg) and battery voltage, so the hub can detect lost packets. The hub uses Wi-Fi (nRF7002) to reach the internet, because a gym already has Wi-Fi and it is much faster for firmware downloads.                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Security requirements and implementation      | Firmware images are signed with ECDSA-P256, and MCUboot rejects anything with a bad signature or hash (SEC-04). The hub only talks to Memfault over TLS and only downloads releases from HTTPS URLs. On the dashboard, Supabase row-level security keeps each gym's data separate and members only see machine names and states (SEC-01/08). Only motion state, battery, signal and firmware are stored, nothing that identifies a person (SEC-02). Hub keys are random, shown once and stored as a SHA-256 hash, and only managers can create them or assign units (SEC-06/07).                                                                                                                                                                                                                                                                                                     |
| Bootloading and OTA                           | Both boards run MCUboot (see 3.5 for sizes and memory map). The hub checks Memfault for a new release over HTTPS every 60s, downloads it into slot 1 in its external SPI flash, and reboots into a trial image. The trial is only confirmed if the hub reconnects to Wi-Fi within 2 minutes without crashing; otherwise MCUboot reverts. Sensor images go to the hub over Wi-Fi and the hub relays them to the sensor over LoRa. The sensor stores the image in internal flash at 0x90000 and has a 5-minute trial in which the IMU and radio must pass their self-tests.                                                                                                                                                                                                                                                                                                            |
| Closed-loop AI development                    | Claude Code builds and flashes the sensor firmware, then checks the result on hardware with the scripts in `hil/`: the Saleae captures the D6 wake marker, the hub log confirms the OCCUPIED packet arrived, and the PPK2 measures charge per wake. Each tool ends with a pass/fail JSON line that Claude reads to decide what to change next. We used it to validate motion wake-up and reporting, and to cut charge per wake by 24% by lowering LoRa TX power (see 3.7).                                                                                                                                                                                                                                                                                                                                                                                                         |
| Fleet management                              | The hub reports to Memfault (with nRF Cloud) every 60s, with data including number of sensors seen, sensors online, machines occupied and the hub's supply voltage, plus the SDK's stack, heap and Wi-Fi statistics. Crashes are saved as RAM coredumps and uploaded on the next connection. Memfault also hosts our firmware releases for OTA (see 3.6).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Data collection and transmission to the cloud | The sensor checks the IMU's motion detector every 5 s and sends OCCUPIED over LoRa as soon as the weight stack moves, VACANT after 20 s without motion, and a heartbeat every 5 minutes. The hub keeps a table of every unit (state, RSSI, lost packets, battery, firmware) and flags a unit offline after 605 s, two missed heartbeats. A Python script on a laptop reads the hub over USB and uploads each state change within 1-2 s, plus each unit's battery, signal and firmware every 15 s, to Supabase over HTTPS. Hub 1.0.18 can also post to Supabase over Wi-Fi itself (SRS-05), but its TLS certificate setup still fails, so we use the laptop script. The dashboard shows a machine as in use from its OCCUPIED report until its VACANT report, builds usage history and alerts from these reports, and marks a unit "Not connected" after 11 minutes without a report. |

### Dashboard

Spotter has two web apps on one backend, hosted at [5180spotter.netlify.app](https://5180spotter.netlify.app/): a **member app** (`/app/`) that shows gym-goers which machines are free, with no login, and a **manager dashboard** (`/manager/`) for gym staff. The sites are plain HTML/JS on Netlify, and the data lives in Supabase (Postgres). Sensor reports reach Supabase through the hub, and all status and alert logic runs in SQL on the server so every screen agrees. Setup and details are in [`dashboard/README.md`](https://github.com/ese5180/team05-iot-venture/blob/main/dashboard/README.md).

A machine shows as:

- **In use** if its unit reported motion until a vacant report
- **Available** if the unit has been heard from recently but isn't in use
- **Not connected** if no unit is assigned or nothing has been heard for 11 minutes (two missed 5-minute heartbeats)

**Overview:** the live floor (each machine's state, grouped by category, refreshed every 15 s), counts of machines in use, available and not connected, today's usage by hour, open alerts, and whether the hub is online.

![Manager dashboard overview](image/README/1796053624038.png)

**Machines & units:** new units the hub has heard show up under "Units waiting for setup". A manager shakes a unit to see which row it is, then assigns it a machine name. Each machine shows its unit ID, status, signal strength (RSSI from the hub) and last report, and the battery table estimates days left from each unit's report rate and our PPK2 measurements. Each unit sends its battery voltage with every report; the bench units in this screenshot sent no reading, so the battery column is empty.

![Machines and units page](image/README/1796053513317.png)

**Usage analytics:** utilization per machine, a busy-times heatmap by day and hour, daily utilization and an average day, over 7, 30, 90 days or a custom range, filtered by category or machine. It also picks out the busiest time, the most used machine and the quietest hour (the best window for maintenance), and exports to CSV. Managers can use this to plan purchases, floor layout and servicing.

![Usage analytics page](image/README/1796053603043.png)

The dashboard also has an **Alerts** page (a unit stops reporting, low battery, hub offline, with browser notifications) and **Settings** (gym hours, status thresholds, hub keys, managers and the member app QR code).

![1797016188921](image/README/1797016188921.png)

## Third-Party Libraries

Spotter is built on these external libraries and services.

* **Firmware:** [nRF Connect SDK v3.4.0](https://github.com/nrfconnect/sdk-nrf) and the [Zephyr RTOS](https://github.com/zephyrproject-rtos/zephyr) it includes, [MCUboot](https://github.com/mcu-tools/mcuboot) (bootloader and image signing), the [Memfault Firmware SDK](https://github.com/memfault/memfault-firmware-sdk), Zephyr's `loramac-node` LoRa backend for the SX1262, MCUmgr/SMP, and Mbed TLS / PSA Crypto for HTTPS.
* **Laptop tools:** [smpclient](https://github.com/intercreate/smpclient) and [smp](https://github.com/JPHutchins/smp) (sensor FOTA), [pyserial](https://github.com/pyserial/pyserial), [ppk2-api](https://github.com/IRNAS/ppk2-api-python) (PPK2), [logic2-automation](https://github.com/saleae/logic2-automation) (Saleae), and [matplotlib](https://matplotlib.org/) (HIL plots).
* **Website:** [supabase-js](https://github.com/supabase/supabase-js) 2.45.4, [Preact + htm](https://github.com/developit/htm) 3.1.1, and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, loaded from public CDNs.
* **Services:** [Supabase](https://supabase.com/) (Postgres backend), [Netlify](https://www.netlify.com/) (website hosting), and [Memfault / nRF Cloud](https://memfault.com/) (fleet management).

## 3.13 Final Report

(3.13.1) Create a website & list your GitHub Website URL

TODO FILL IN WEBSITE

(3.13.2) SRS Validation:

Overall, our project was able to meet all of the defined software requirements. The verification for three of them are shown below:

* SRS-02: The sense unit shall send an OCCUPIED packet to the hub via LoRa within one check (5 s) of motion, and a VACANT packet after a configurable duration of time.
* To validate this, we set up a stopwatch and used moved the hub units to track when the relevant signals were logged. We watched the member side dashboard to see how long it took for the change to appear, and also the software logs to see when the signals were actually sent. For the configurable duration, we set it to 20 seconds for the purposes of keeping the demo video short, but in reality the gym manager would probably configure for it to be longer.
* Video: [drive.google.com/file/d/1bPim8L7DiYwrH5asHUxkMebI7opYmJzf/view?usp=sharing](https://drive.google.com/file/d/1bPim8L7DiYwrH5asHUxkMebI7opYmJzf/view?usp=sharing)
* In this video, all four gym units are powered on, but two are being used to demonstrate the consistency and lack of false positives. In the left hand side is the log, representing the information that is being sent from the gym units to the hub, and then from the hub to the dashboard. We can see that anytime the machine reports vacant and the unit is moved, an occupied state is sent within 5 seconds, and in around 20 seconds of not moving, the vacant state is sent. There is some margin to these measurements, given processing delays and uploading speed, but the video demonstrates these features being met. For this requirement, the logging has a much stricter requirement, as the dashboard takes longer to update, and so the dashboard doesn't have the same requirements (demonstrated later)
* SRS-03: The sense unit shall send a heartbeat packet every 300 s when no motion is detected. Every packet shall carry the unit's device ID, sequence number, firmware version, state, time in that state, motion score and battery voltage.
* To verify this, we logged the signals, checking for the heartbeat messages. By logging the required information, we are able to validate that these messages are continuously being sent while the device is powered on.
* Video: [drive.google.com/file/d/1QN4F7ZGpuM5YNNp_QU8EXf6_Z8qDbab2/view?usp=sharing](https://drive.google.com/file/d/1QN4F7ZGpuM5YNNp_QU8EXf6_Z8qDbab2/view?usp=sharing)
* In the video, it can be shown that when there is no motion, there are 300s between heartbeat signals. When there is motion detected, it resets this counter and the next heartbeat will come 300s after the vacant signal. We can also see that the requirements including the data are specified, as the packet carries the device ID (we're watching for one specific node in the video), sequence number, firmware version, time in that state, motion, and battery voltage. In the video, we can also see that the last heartbeat comes exactly 300 seconds after the last vacant state after I moved the unit and then let it rest.
* SRS-06: The app shall display accurate, real-time gym usage data and machine states to users, with occupancy changes appearing within about 1 minute.
* This is verified in the same demonstration as SRS-02, where we had the manager and member dashboards side by side. The manager left board is on the left side of the big monitor, and the member dashboard is on the side. As we can see, according to the logs, within 1 minute the dashboards respond appropriately.
* Video: [drive.google.com/file/d/1bPim8L7DiYwrH5asHUxkMebI7opYmJzf/view?usp=sharing](https://drive.google.com/file/d/1bPim8L7DiYwrH5asHUxkMebI7opYmJzf/view?usp=sharing)

(3.13.3) HRS Validation

We were also able to meet our hardware requirements, demonstrated below:

* HRS-03: The IMU's motion detector shall detect weight-stack motion, and a still machine shall never be reported as occupied.
* To validate this requirement, we placed four gym units next to the central hub, showing both the manager and member dashboard. Then, we ran experiments of moving each unit, and making sure that both dashboards correspondingly updated with the proper information within 1 minute. The units are placed in order of the machines going down on the dashboard, so the bicep curl is on the left, and the shoulder press is on the right. We ran around 10 occupied to vacant cycles for each unit, totalling to around 40 cycles, and each time, the data was sent properly and the dashboard updated properly from occupied to vacant in 20 seconds of no movement, giving us enough confidence that this requirement was met. Additionally, no false reports that a unit was in use when it was actually not being use were ever recorded.
* Video: [drive.google.com/file/d/1sN1QJhpJnQBv4HGCoxCH5hqMvTWsETcO/view?usp=sharing](https://drive.google.com/file/d/1sN1QJhpJnQBv4HGCoxCH5hqMvTWsETcO/view?usp=sharing)
* HRS-04: The sense unit shall be powered by a rechargeable LiPo battery (~500 mAh) that lasts at least 30 days without being charged or replaced (an average current of about 0.55 mA or less).
* To validate this, we measured a gym unit's current with a Nordic PPK2 during the closed-loop testing in 3.7. The PPK2 powered the XIAO at 3.3 V with USB unplugged, and we recorded one full motion report: the unit wakes up, measures the motion, sends one LoRa packet and goes back to sleep.
* Evidence: [hil_results/20261116-130219_ppk2_lp_txpwr](https://github.com/ese5180/team05-iot-venture/tree/main/hil_results/20261116-130219_ppk2_lp_txpwr) (plot below, raw data and summary)

![PPK2 current for one motion report](image/README/hil_ppk2_after.png)

* The unit drew 7.2 µA while sleeping and used 6.3 mC per report. At 650 reports a day (about 6 hours of machine use), that averages about 55 µA, so the 400 mAh we can use from the battery lasts about 304 days, around 10 times the requirement. These numbers come from our earlier interrupt-based firmware. We didn't re-measure the final polling firmware, which draws a few µA more while sleeping but usually sends fewer packets, so we expect it to still be well above 30 days.
* HRS-07: The hub shall be able to reach and communicate with all sense units within at least a 20 m range in the same room.
* This requirement was validated by walking 20 meters from the hub with a gym unit and ensuring that the dashboard was still being properly updated. This is shown with three cycles, where we measured out over 80 feet away from the hub (24 meters), ensuring that the bicep curl unit was still being marked as in use.
* Video: [drive.google.com/file/d/1OhiphjGKXjSV-bFNozF9iKZtE_3G-T65/view?usp=sharing](https://drive.google.com/file/d/1OhiphjGKXjSV-bFNozF9iKZtE_3G-T65/view?usp=sharing) 

(3.13.4) What parts of your project would you consider a success? Why?

Overall, the scope and technical details of our product were well defined, and the critical parts worked well together once integrated. One of the benefits of our product design was that the architecture was simple, and it only required reliable communication between the gym units to the central hub via LoRa. This allowed the gym units to be very simple, just a battery powered IMU relaying notifications to the hub periodically, and the hub would be the main source of computation, sending updates to the cloud and managing all of the data. Additionally, the LoRa links worked well, receiving sensor signals across the testing sites with very low transmit power (2 dBm), allowing us to extend the battery life of the gym units. Using the closed-loop setup, we were able to decrease the charge per wake cycle by 24%. Additionally, our dashboard worked well with the hub, allowing us to turn raw data reports into an accessible webpage for both gym users and gym managers, based off feedback with our meeting with Penn Recreation.

(3.13.5) What parts of your project didn’t go well? Why?

There were a couple of big integration bugs during testing and also during project scoping. During the design cycle, we had to decide between using raw LoRa and LoRaWAN. We ultimately decided to use LoRa between the gym units and the hub, as this would make it easier to do step by step development and testing during the early bringup stage, whereas LoRaWAN would effectively bypass the hub and communicate straight to the gateway. During the testing phase, we spent a lot of time debugging power-on issues with the gym units, as well as driver issues between the lora backend dashboard system. We also tested different designs with the gym unit firmware, with the main features being whether to use an interrupt based wake system upon motion, or to do polling. Ultimately, we decided to stick with polling, as this would give better accuracy on vacancy/usage states, with the tradeoff being more overall battery consumption and a lower lifespan between charges.

(3.13.6) If you had to do it again, how might you change your development approach given the finite time and money resources?

If we had to do this project again, we would spend more time iterating between different features at the start when doing product refinement. This would include testing low power mode and polling vs using interrupts earlier on. It would've also been more beneficial to write test cases based off product requirements earlier on, to make sure that features were all being met at different stages of product development. This would have made it easier to catch bugs earlier on, and also to ensure overall functionality.

(3.13.7) Would you change your system design after this development cycle? For example:

* Was your wireless communication protocol the correct choice?
* Would other sensors or actuators work better?
* Did your target market want something different?

We would definitely explore the LoRaWAN approach, and see if there was any meaningful differences in communication speeds, data loss, or convenience/cost savings. We think that LoRa was the right approach given the range and environmental conditions that Spotter would be used in, but we definitely would want to see if LoRaWAN offered any major benefits. The IMU choice worked very well, as demonstrated with the hardware requirements and overall reliability

In addition to these questions, include evidence of your product working.

(3.13.8) Images of your final product hardware implementation

![1797006070916](image/README/1797006070916.jpg)![1797006133518](image/README/1797006133518.jpg)![1797006142245](image/README/1797006142245.jpg)![1797006148057](image/README/1797006148057.jpg)![1797006151827](image/README/1797006151827.jpg)![1797006155011](image/README/1797006155011.jpg)

(3.13.9) A <=5 minute video demonstrating:

* A brief introduction to your product
* Your product’s hardware is operating as designed (sensors collect data, actuators perform operations, algorithms manipulate data, etc.)
* Memfault and/or AWS IoT integration features for device management and data collection
* And… anything else you think is critical!

Video link: 

(3.13.10) Ensure your source code for all firmware and software is uploaded into this repository.

Done

(3.13.11) AI Disclosure: How did you leverage AI throughout this project?

Claude Code and Codex were thoroughly used for code development for this project, more prominently during the closed-loop HIL assignment. It became very useful when organizing worktree, big config files between different features, and integrating all of the code in the repository. It was also used during the debugging process to triage issues. For instance, codex noticed in the code that in a previous firmware revision, the bootloader could get stuck during the wake-process, meaning that it could never send accurate occupancy signals to the hub until it was reset. It was helpful to use AI to look through large sections of code for possible failure modes, as well as improvements.
