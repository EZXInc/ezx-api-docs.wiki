# 🧪 EZX Broker Simulator

This page provides an overview of how to use the EZX Broker Simulator to test your trading application by simulating common execution behaviors.

---

## 🔧 How to Run Simulations

To activate simulation behavior:
- Use specific `symbol` patterns (e.g., `JBL`, `AA`, etc.)
- Or set the `Text` field on your order to a simulation code (e.g., `+FILL`, `+IOC`, etc.)

---

## ⚙️ Configuration Modes

### Random Fill Simulation
Set this in your config XML:

```xml
<RandomModeBlock>
    <RandomFill>true</RandomFill>
    <RandomDelay>10</RandomDelay>
    <Buckets>0</Buckets>
</RandomModeBlock>
```

- Uses 5s and 15s fill delay queues
- Skips if `Text` is set
- Buckets=0 disables ACK-only mode

---

## 🚀 Text-Based Simulations (Text Field)

Common examples:
- `+FILL`: ACK + full fill
- `+A.1.a.3.PFILL`: Partial fill (¼), leaves order open
- `+IOC`: Partial fill + cancel
- `+IOC2`: Cancel only, no fills

Replace tests:
- `+C.1.a.2`: Replace is rejected

Cancel chains and edge cases:
- `+B.1.b.2`: New, ACK, PAFI, Cancel, CANR, Cancel, CAND
- `+B.1.a.3`: Cancel pending, then cancel reject
- `+J.1.d.1`: ACK, PAFI, Done, CORE, CANE

---

## 🧬 Symbol-Based Hardcoded Behavior

### Partial / Full Fill Logic

- **3-character tickers**: Partial fill if symbol starts with a letter < M
- **Non-3-character**: Full fill
- `SPY US`: Simulates short-sell rejection

### Cancel Reject Tickers
- `JBL`, `Z`, `DEX`

### Replace Reject Tickers
- `JBL`, `REPLREJ`

### No Response Symbols
- `CIEN`, `BXP`

### ACK Only
- `CP`, `JNJ`, `MSFT`, `T`, `KO`

### Special Replace Logic
- `EK`, `GOOG`, `TY`, `AA` (replace → partial fill → full fill)

### Commission Testing
- Set `Price = 999` to return commission tags `12` and `13`

---

## 🔀 Multi-Leg Order Testing

Set `TargetLocationID` or `TargetSubID` to indicate broker behavior:
- `BAML`, `INET` trigger specific simulations
- Legs like `AAPL`, `GOOG`, `GE` yield partials, rejects, etc.

---

## 🧰 Useful Tools

### SimulatorCommandSender

Run:
```bash
/usr/iServer/scripts/simulatorCommandSender.sh -i localhost -p 18000 -m marketdatatest
```

Used to:
- Start market data streaming
- Push FIX messages for testing

### Send FIX Messages

```bash
simulatorCommandSender.sh -i localhost -p 18000 -m sendmessage /path/to/file.txt
```

Example file contents:
```
EZX-TEST|8=FIX.4.2^A9=384^A35=AB...
```

---

## 🧼 Cleanup

Any references to specific client test cases (e.g., FEIS) were removed from this page.

If you need a specific simulation scenario not listed here, please contact [support@ezxinc.com](mailto:support@ezxinc.com).

