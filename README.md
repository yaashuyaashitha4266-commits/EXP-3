## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** | YAASHITHA P| **Reg. No.:** |26002245 |
|---|---|---|---|
| **Date:** | 5/12/26| **Batch / Section:** | 26ODJ102|

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="1280" height="645" alt="WhatsApp Image 2026-12-05 at 8 31 50 PM" src="https://github.com/user-attachments/assets/28e796fd-0563-4ab8-803f-e51d67c2daef" />


**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

<img width="1280" height="809" alt="WhatsApp Image 2026-12-05 at 8 32 09 PM" src="https://github.com/user-attachments/assets/485aeac9-f66e-40bf-baa2-ba57cda6db3b" />



## B. CROSS CONNECTION

### Circuit diagram

<img width="1280" height="871" alt="WhatsApp Image 2026-12-05 at 8 32 28 PM" src="https://github.com/user-attachments/assets/b5940eb5-86d2-488d-8dd6-093a42cdaea2" />

**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

<img width="1280" height="644" alt="WhatsApp Image 2026-12-05 at 8 37 37 PM" src="https://github.com/user-attachments/assets/5df23386-2be9-467f-8edc-44105c69af8c" />



## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="1080" height="425" alt="WhatsApp Image 2026-12-05 at 8 38 27 PM" src="https://github.com/user-attachments/assets/e09e1db7-484a-4d82-9095-340864737d11" />


**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

<img width="1080" height="282" alt="WhatsApp Image 2026-12-05 at 8 41 53 PM" src="https://github.com/user-attachments/assets/5a0f895d-7f30-4ad7-ad7e-810e9430209e" />


**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
