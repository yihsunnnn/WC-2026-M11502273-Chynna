
# LAB6
## Task 1: LEO Channel and Initial Synchronization

### Screenshot

<img width="810" height="237" alt="T2uelog" src="https://github.com/user-attachments/assets/9e35dbff-76d8-414f-81cf-0ef4974ea936" />


The UE successfully loads the SAT_LEO_TRANS channel model and synchronizes with the cell under propagation delay and Doppler shift.

### Recorded Values

| Parameter | Value |
|---|---|
| Satellite orbit height | 600 km |
| Configured propagation delay | 20 ms |
| Observed downlink delay | 18.885125 ms |
| Observed DL Doppler shift | 57.341459 kHz |
| PCI | 0 |

### Questions

**1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?**

The propagation delay is the initial delay set in the RFsimulator. The downlink delay is calculated by the LEO channel model. They are different because the satellite is moving and the signal travel distance changes.

**2. Which line proves that the UE successfully found and synchronized with the cell?**

Line 99, "Initial sync successful, PCI: 0", proves that the UE successfully found and synchronized with the cell.

## Task 2: NR and NTN System Information


### Step 1: Find MIB and SIB1

#### Screenshot 2: MIB

<img width="987" height="752" alt="T2mib" src="https://github.com/user-attachments/assets/f4ad6a2e-ef7f-4419-a34c-5ba432e77c67" />


The MIB is transmitted through the BCH transport channel in Frame 3345.

#### Screenshot 3: SIB1

<img width="957" height="806" alt="T2sib1" src="https://github.com/user-attachments/assets/178323be-6a27-4142-b52b-d5aefbe132e6" />


The SIB1 is transmitted through the DL-SCH transport channel in Frame 3346. The tracking area code is 1.

#### Recorded Values

| Parameter | Value |
|---|---|
| MIB frame number | 3345 |
| MIB transport channel | BCH (0) |
| SIB1 frame number | 3346 |
| SIB1 transport channel | DL-SCH (4) |
| SIB1 trackingAreaCode | 000001 (1) |




#### Questions

**1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?**

MIB and SIB1 are broadcast regularly by the gNB. This allows new UEs to receive system information whenever they try to access the network.

**2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?**

The UE needs MIB to obtain basic cell information. It also needs SIB1 to obtain cell access information and Random Access settings. Without this information, the UE cannot continue the normal access procedure.


### Step 2: Find SIB19

#### Screenshot 4: SIB19 in Wireshark

<img width="990" height="857" alt="T2sib19" src="https://github.com/user-attachments/assets/8c595c8b-8c9b-4632-8c33-fb25177b2b62" />


SIB19 provides NTN configuration information, including timing advance, timing drift, and satellite position and velocity.

#### Recorded Values

| Parameter | Value |
|---|---|
| SIB19 frame number | 3334 |
| Transport channel | DL-SCH (4) |
| ntn-UlSyncValidityDuration-r17 | s5 (5 seconds) |
| cellSpecificKoffset-r17 | 40 |
| ta-Common-r17 | 4621503 |
| ta-CommonDrift-r17 | -230429 |
| ephemerisInfo-r17 type | positionVelocity-r17 (0) |

#### Screenshot 5: SIB19 and NTN Compensation in UE Log

<img width="936" height="561" alt="T3-1log" src="https://github.com/user-attachments/assets/f33b80cb-420c-415d-abc2-9bb9e4ac684b" />


Line 109 shows that the UE received SIB19. Line 112 shows that the UE calculated the NTN timing advance.

| UE Log Parameter | Value |
|---|---|
| Found SIB19 | Line 109 |
| k_offset | 40 ms (40 slots) |
| total_ta_ms | 37.652265 ms |
| total_ta_drift | -92.171345 µs/s |
| computed timing_advance | 289136 samples |

#### Questions

**1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?**

SIB19 provides NTN-specific information, such as timing advance, timing drift, scheduling offset, and satellite position and velocity.

**2. Why does an NTN UE need timing/drift and satellite position/velocity information?**

The satellite moves quickly, so the signal travel time and Doppler shift change. The UE needs this information to adjust its transmission timing and frequency.

**3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?**

Yes. The value in Wireshark is 40, and the value in the UE log is 40 ms (40 slots). This shows that the UE received and applied the scheduling offset provided by SIB19.


## Task 3: Random Access

### Step 1: Find Msg1 PRACH

#### Screenshot 6: PRACH in UE Log

[Insert Screenshot 6 here]

The UE sends only one PRACH preamble and successfully completes Random Access.

#### Screenshot 7: PRACH in Wireshark

<img width="990" height="645" alt="T3PRACH Wireshark" src="https://github.com/user-attachments/assets/19769d19-751a-4dad-b09c-76c9ec0ce80f" />


Frame 3319 shows RAPID 19 and RACH Attempt Number 0.

#### Recorded Values

| Parameter | Value |
|---|---|
| Number of PRACH transmissions in UE log | 1 |
| Successful-chain PRACH frame.slot | 918.4 |
| Successful-chain preambleIndex | 19 |
| PRACH tracer frame number | 3319 |
| RAPID | 19 |
| RACH Attempt Number | 0 |

#### Questions

**1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?**

Both values are 19. This indicates that the UE log and the gNB tracer record correspond to the same Random Access attempt.

**2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?**

No. Some PRACH transmissions may not be detected by the gNB or recorded by the tracer. In this experiment, the UE log shows only one PRACH transmission, and Random Access succeeds on the first attempt.


### Step 2: Find Msg2 RAR

#### Screenshot 8: Msg2 RAR

<img width="992" height="775" alt="8" src="https://github.com/user-attachments/assets/55ecbbf8-46fb-43f5-88a4-655ce668556e" />


The gNB sends a Random Access Response with RAPID 19 and assigns a Temporary C-RNTI of 5264 to the UE.

#### Recorded Values

| Parameter | Value |
|---|---|
| RAR frame number | 3320 |
| RA-RNTI | 0x0041 (65) |
| RAPID | 19 |
| Timing Advance | 1 |
| Temporary C-RNTI | 0x1490 (5264) |

#### Questions

**1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?**

Yes. Both values are 19. This indicates that the RAR corresponds to the PRACH preamble sent by the UE.

**2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?**

The Temporary C-RNTI is used to identify the UE during Random Access. The same RNTI should appear in Msg3 RRCSetupRequest and Msg4 RRCSetup.



## Task 4: RRC Connection Setup

### Step 1: Find Msg3 RRCSetupRequest

#### Screenshot 9: Msg3 RRCSetupRequest

<img width="1011" height="912" alt="9" src="https://github.com/user-attachments/assets/e8fa51ea-3e0e-4870-8b99-3bea4962d545" />


The UE sends an RRCSetupRequest to the gNB through the UL-SCH transport channel.

#### Recorded Values

| Parameter | Value |
|---|---|
| RRCSetupRequest frame number | 3327 |
| Context RNTI | 0x1490 (5264) |
| ue-Identity type | randomValue (1) |
| establishmentCause | mo-Signalling (3) |

#### Questions

**1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?**

Yes. Both values are 5264. This indicates that the UE uses the identity assigned by the gNB in the RAR to send Msg3.

**2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?**

No. RRCSetupRequest only shows that the UE has requested an RRC connection. The gNB must send RRCSetup, and the UE must send RRCSetupComplete to finish the procedure.


### Step 2: Find Msg4 RRCSetup

#### Screenshot 10: Msg4 RRCSetup

[Insert Screenshot 10 here]

The gNB sends RRCSetup with Contention Resolution to the UE. It also configures SRB1 for further RRC communication.

#### Recorded Values


| Parameter | Value |
|---|---|
| RRCSetup frame number | 3328 |
| Context RNTI | 0x1490 (5264) |
| rrc-TransactionIdentifier | 1 |
| Contention Resolution present | Yes |
| SRB identity | 1 |


#### Questions

**1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?**

This message is sent from the gNB to the UE. It completes contention resolution and provides the RRC configuration to the UE.

**2. Contention Resolution and RRCSetup appear in the same downlink message, which also contains SRB1 and masterCellGroup. What is the gNB completing or configuring here?**

The gNB completes contention resolution and configures SRB1 and the master cell group. These settings allow the UE to continue RRC communication and send RRCSetupComplete.


### Step 3: Find RRCSetupComplete

#### Screenshot 11: RRCSetupComplete

<img width="945" height="936" alt="T4Msg4 RRCSetup" src="https://github.com/user-attachments/assets/b2abd112-cc6a-4090-88ba-d540dcafce7c" />


The UE sends RRCSetupComplete through SRB1. Three RLC fragments are successfully reassembled into 38 bytes, allowing Wireshark to decode the complete RRC message.

#### Recorded Values

| Parameter | Value |
|---|---|
| RRCSetupComplete frame number | 3349 |
| Context RNTI | 0x1490 (5264) |
| rrc-TransactionIdentifier | 1 |
| selectedPLMN-Identity | 1 |

#### Questions

**1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?**

Yes. The RNTI is 5264 in RAR, RRCSetup, and RRCSetupComplete. The transaction ID is 1 in both RRCSetup and RRCSetupComplete. This confirms that these messages belong to the same successful RRC Connection Setup procedure.


**2. Which procedure is completed by RRCSetupComplete? Even if it carries a dedicatedNAS-Message, can you conclude that 5GC Registration is complete?**

RRCSetupComplete completes the RRC Connection Setup procedure. Although it carries a NAS Registration Request, it does not prove that 5GC Registration is complete.

### Step 4: Confirm the RRC state

#### Screenshot 12: RRC State
<img width="812" height="376" alt="T4 12RRC" src="https://github.com/user-attachments/assets/57706804-e619-4350-8f7f-304a8f287397" />


The UE successfully completes Random Access, receives RRCSetup, enters NR_RRC_CONNECTED, and generates RRCSetupComplete. The gNB also confirms that RRCSetupComplete was received.

#### Recorded Values

| Log Message | Line Number |
|---|---|
| 4-Step RA procedure succeeded | 122 |
| Received NR_RRCSetup | 123 |
| State = NR_RRC_CONNECTED | 125 |
| Generating RRCSetupComplete | 127 |
| Received RRCSetupComplete (gNB) | 236 |

#### Questions

**1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?**

Random Access success only shows that the UE has completed the access procedure. The UE still needs to apply the RRC configuration and send RRCSetupComplete to the gNB.

**2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?**

It proves that the UE has entered the RRC_CONNECTED state. It does not prove that 5GC Registration or PDU Session establishment is complete because they are separate procedures.
## Task 5: MSC and Comparison

### Step 1: Message Sequence Chart

```mermaid
sequenceDiagram
    participant UE
    participant gNB as NTN gNB

    Note over UE,gNB: LEO satellite, 600 km
    Note over UE,gNB: Propagation delay = 20 ms

    gNB->>UE: MIB (BCH)
    gNB->>UE: SIB1 (TAC = 1)
    gNB->>UE: SIB19 (Koffset = 40)

    Note over UE: NTN timing compensation

    UE->>gNB: Msg1 PRACH (Frame 3319, RAPID 19)
    gNB->>UE: Msg2 RAR (Frame 3320, TC-RNTI 5264)
    UE->>gNB: Msg3 RRCSetupRequest (Frame 3327)
    gNB->>UE: Msg4 RRCSetup (Frame 3328)

    Note over UE: Contention Resolution successful
    Note over UE: RRC_CONNECTED

    UE->>gNB: RRCSetupComplete (Frame 3349)

    Note over UE,gNB: RRC Connection Setup completed<img width="810" height="237" alt="T2uelog" src="https://github.com/user-attachments/assets/bb07a244-abdd-439a-913a-6ac4880d7606" />
