# AX.25 / TH-D74 / Bluetooth Setup

This directory contains working scripts and configuration
used for AX.25 packet operations with:

- Kenwood TH-D74
- Bluetooth RFCOMM
- kissattach
- axcall
- Linux AX.25 stack

---

## Clean Startup Sequence

1. Ensure HT is ON
2. Ensure correct frequency
3. Run:

    bt bind
    kiss attach
    pkt

---

## Scripts

### bt
Handles Bluetooth bind/release for TH-D74.

### kiss
Attaches / detaches KISS via kissattach and sets parameters.

### pkt
Convenience wrapper:
- Ensures rfcomm binding
- Starts kissattach
- Configures kissparms
- Runs axcall

---

## Known Good Parameters

- Packet Speed: 1200
- TNC Mode: KISS
- Band: A
- Frequency: 145.73
- axports entry:

    thd74 AE4OK-7 1200 255 7 Kenwood TH-D74 Packet TNC

---

## Common Failure Modes

- HT powered off → long T1 retry delay
- Wrong frequency → SABM retries
- rfcomm not bound → /dev/rfcomm0 missing
- Multiple kissattach instances running

