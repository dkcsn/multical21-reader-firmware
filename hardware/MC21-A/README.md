# MC21-A · Multical 21 receiver

**Prototype A** combines an ESP32-S3-WROOM-1-N16R8, an Ebyte E07-900M10S CC1101 module and a printed inverted-F antenna on a two-layer 50 × 76 mm board. USB-C supplies 5 V and connects to the S3's native USB port. A dedicated timer resets the controller even if the application stops responding.

**Validation status** — CAD and exported fabrication data checked. No board has been assembled or measured. The enclosure has not been printed. Existing ESP32-S2 firmware images are incompatible with this S3 design.

![KiCad rendering of the assembled receiver](images/iso.png)

## Files

| Item | Download or open |
|---|---|
| KiCad 10 | [Project](MC21-A.kicad_pro) · [Schematic](MC21-A.kicad_sch) · [Board](MC21-A.kicad_pcb) |
| Workshop | [Circuit PDF](MC21-A.pdf) · [Placement drawing](assembly.pdf) · [BOM and nominal coordinates](BOM.csv) |
| Bare PCB | [JLCPCB Gerber and drill ZIP](production/MC21-A-JLCPCB.zip) |
| 3D | [Assembled VRML model, zipped](MC21-A-3D.zip) · [Top](images/front.png) · [Bottom](images/back.png) |
| Enclosure | [Base STL](enclosure/MC21-A-base.stl) · [Lid STL with reset tab](enclosure/MC21-A-lid.stl) |

Download the complete directory to preserve the local footprint and symbol libraries. Open the project in KiCad 10 with its standard 3D libraries installed. In PCB Editor press **Alt+3**. The Ebyte shield, IPX socket and reset timer use simplified local models. Renderings show the intended assembly. Use the manufacturer drawings for tolerances.

| Component side | Ground and test legend |
|:---:|:---:|
| ![Component side](images/front.png) | ![Reverse side](images/back.png) |

## Fabricating the first boards

Use the bare-board ZIP alone for the [JLCPCB](https://jlcpcb.com/capabilities/pcb-capabilities) prototype quote. Choose FR-4, **2 layers, 0.8 mm finished thickness, 1 oz copper**, green solder mask on both sides, white legend and ENIG. Use tented vias and keep the order number away from the antenna. Changing thickness changes the RF feed and button clearance.

1. Check the preview for a single closed 50 × 76 mm profile. The ZIP contains seven Gerbers and separate metric plated and non-plated Excellon files. Do not mirror the bottom or add the drill files twice.
2. Check two 0.65 mm locating holes and four plated USB shield slots, 0.60 mm wide. Expect 127 routing/stitching vias with 0.30 mm drills and twelve 0.20 mm thermal holes at U1. Review the manufacturer's DFM report before accepting an order.
3. Confirm that only the antenna occupies the last 22 mm of the front copper layer. The back copper ends at 54 mm. Leave the mask on the radiator. The ESP antenna overhangs the opposite edge by about 6.4 mm.
4. Use the placement drawing to fit 35 parts on the top. C9 and C10 start empty. The BOM coordinates use the top left of the board and positive Y down. Check supplier part IDs, stock, stencil and rotations separately for assembly service. This package targets bare-board fabrication.

## Assembly and first power

- Verify the 22-pad [E07-900M10S layout](https://www.cdebyte.com/products/E07-900M10S/2) before soldering. Pin 1 faces the bottom right and the IPX socket faces the bottom left. Leave IPX disconnected. Check the U1 exposed pad soldering and the USB shield tabs under magnification.
- Use the adjustable [TPS62160DGKR](https://www.ti.com/lit/ds/symlink/tps62160.pdf), VSSOP-8. R13 = 100 kΩ from output to FB and R14 = 32 kΩ from FB to ground set 0.8 × (1 + 100/32) = 3.30 V. Check the MLCCs' effective capacitance at operating bias. Use a regulated 5 V source with current limiting. Measure TP1 against TP6 before fitting U1 and U2. Check ripple and voltage dips under Wi-Fi load before unattended use.
- Fit FB1, R9 and Z1 as 0 Ω links. U4 is the [STM6519APAAUB6F](https://www.st.com/resource/en/datasheet/stm6519.pdf), active low with open-drain reset. Hold SW1 for nominally 7.5 s to pulse EN. The circuit itself does not erase settings. Short presses are available on GPIO4. The [RGB LED](https://www.we-online.com/components/products/datasheet/150141M173100.pdf) uses a common anode. Its factory polarity mark identifies the red cathode, pad 3. The board dot marks pad 1.
- Check USB enumeration with the cable in both orientations. The [USB4105](https://gct.co/files/drawings/usb4105.pdf) footprint gives the locating holes extra clearance by trimming the inner ends of the ground lands by 0.08 mm. Check plug seating with the lid fitted. Use only 3.3 V logic on the UART pads.

## Firmware port

Use a separate S3 build for the [N16R8 module](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf) with 16 MB flash, 8 MB octal PSRAM and a partition table with two OTA slots. Reserve GPIO35–37. A new board needs USB provisioning and a tested backup restore before replacing an existing reader. Additional RAM alone does not establish reliable GitHub updates.

| Function | S3 GPIO |
|---|---|
| CC1101 CSn, MOSI, SCLK, MISO | 10, 11, 12, 13 |
| GDO0, GDO2 | 14, 5 |
| Key, RGB red / green / blue | 4, 15 / 16 / 17, all active low |
| Native USB D− / D+ | 19 / 20 |
| Boot, UART RX / TX | 0, 44 / 43 |

TP1–TP6 expose 3V3, EN, GPIO0, RX, TX and GND respectively. For recovery pull GPIO0 low during reset, release it after boot and connect the native USB port. Confirm PSRAM detection, reset behavior, radio identity, valid meter frames, MQTT, legacy JSON and OTA rollback on the bench. Run an overnight Wi-Fi reconnection test.

## Antenna validation

The radiator adapts [TI DN023, figure 2](https://www.ti.com/lit/an/swra228c/swra228c.pdf) with a 43 × 20 mm outline, 1 mm trace, 2 mm feed leg and a 9 mm end section. The reference ground plane differs from ours. Frequency, impedance and reception range require measurement. DC continuity between ANT and ground is intentional at the shorting leg.

Remove Z1 to isolate the module. Measure the antenna side at the matching network with a calibrated fixture and a short ground connection. Tune in the final plastic case, adjust the free end and matching parts if needed, then refit the series link or selected component. Compare valid frames per hour and RSSI at the same meter position with Wi-Fi active. Keep metal, cables and mounting hardware away from both antennas.

## Printable enclosure

![CAD view of the closed enclosure and empty base](images/enclosure.png)

The **55.2 × 87.7 × 11.8 mm** snap enclosure has four catches, a USB opening, an LED aperture and a flexible lid tab with an integral plunger. Both original STL parts are in millimetres and oriented for printing. The example of a [button built into an enclosure](https://www.printables.com/model/971959-ebus-adapter-shield-c6/files) inspired the concept. The dimensions and meshes were developed for MC21-A.

Start with PETG, a 0.4 mm nozzle, 0.2 mm layers and three perimeters at 100% scale. Print the base on its floor and the lid outer face down. Keep supports out of the 0.8 mm slot. Avoid conductive or metal-filled filaments. Use a dry indoor location. The case is vented through the openings and has no ingress rating.

Seat the USB edge first with the board on the six ledges. Align the reset tab with the 3.8 mm high PTS647 switch. The nominal plunger gap is 0.25 mm with the PCB seated. Before snapping the lid shut, check free return, short press and sustained reset. Check that the closed case does not hold the button down. Confirm the snap fit, LED visibility and cable clearance on a trial print. Adjust for printer tolerances before printing more.

## Checks and library sources

KiCad 10.0.9 reported zero ERC and DRC violations, zero unrouted pads and zero schematic parity differences after zone refill. An independent Gerbonara readback compared all 189 numbered pad centres and plated connections with the PCB. The 62 named nets including unused pins form 61 copper groups, with the intended antenna net tie. Gerbonara flagged the position of KiCad's G90 absolute-mode declaration after the drill header. Both files parsed at the correct absolute positions. Both STL meshes reloaded as single watertight solids. Nominal interference checks covered the two shells, PCB, modules, switch, LED, USB plug envelope and inductor. These are digital checks only.

Standard land patterns and 3D geometry are from the [KiCad libraries](https://www.kicad.org/libraries/license/) by KiCad library contributors under CC BY-SA 4.0 with the KiCad exception. The local copies simplify markings and metadata and adapt the USB ground pads. The Ebyte, UDFN6 and antenna footprints are project specific.
