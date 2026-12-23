# modbus

Zero-dependency, pure-[Lin](https://github.com/linlang-dev/lin) Sans-IO **Modbus RTU** and **Modbus TCP** protocol library with an `@NoGC` core (`CRC-16/MODBUS` and PDU codec) and an optional `ModbusTcpClient` gated behind `@file:When(BuildTarget.HAS_NET)`.

## Features

- **Pure Lin, zero dependencies**: No FFI, no `unsafe`, no external packages.
- **Sans-IO protocol core**:
  - **Modbus RTU**: Unit ID + PDU + little-endian CRC-16/MODBUS using a `.rodata` `const Slice[U16]` lookup table (`@NoGC`).
  - **Modbus TCP**: 7-byte MBAP header validation (`protocolId == 0`, strict length bounds, `TransactionMismatch` detection).
- **Supported function codes**: `FC01`, `FC02`, `FC03`, `FC04`, `FC05`, `FC06`, `FC15` (`0x0F`), `FC16` (`0x10`).
- **Exception decoding**: Structured `ModbusErrorKind.Exception(U8)` covering codes `0x01..0x0B` (`ModbusExceptionName`).
- **Pre-allocation safety**: `ModbusLimits` (`maxPduBytes = 253`, `maxRtuBytes = 256`, `maxRegs = 125`) validated before decoding or allocating.
- **Thin TCP client**: `ModbusTcpClient` (`HAS_NET`) with per-client buffer reuse and `io.IoErrorKind.TimedOut` mapping to `ModbusErrorKind.Timeout`.

## Quick Start

### Installation

```toml
[dependencies]
modbus = { pkg = "lin-community/modbus", version = ">=0.1.0" }
```

### Sans-IO RTU & TCP Framing

```lin
import modbus

let rtuReq = match modbus.EncodeRtuRequest(0x01u8, .ReadHoldingRegisters(0x0000u16, 0x0002u16)) {
	.Ok(bytes) => bytes // [01, 03, 00, 00, 00, 02, C4, 0B]
	.Err(err) => panic err.ToString()
}

let tcpReq = match modbus.EncodeTcpRequest(0x1234u16, 0x01u8, .ReadHoldingRegisters(0x0010u16, 0x0002u16)) {
	.Ok(bytes) => bytes
	.Err(err) => panic err.ToString()
}

// Decode a TCP response and verify transaction ID
match modbus.DecodeTcpResponse(tcpRespBytes.AsSlice(), 0x1234u16) {
	.Ok(res) => match res.response {
		.Registers(_, vals) => println(vals.Len())
		_ => {}
	}
	.Err(err) => println(err.kind.ToString())
}
```

### Zero-Allocation `@NoGC` Fast Path

```lin
import modbus

var out = Array[U8, 256].Zero()
let limits = modbus.ModbusLimits.Default()
let n = match modbus.EncodeRtuReadHoldingInto(0x01u8, 0x0000u16, 0x0002u16, limits, var out) {
	.Ok(len) => len
	.Err(kind) => panic kind.ToString()
}
let frame = out.AsSlice()
let ok = modbus.VerifyCrc16Modbus(frame[0..n])
```

### `ModbusTcpClient` (`HAS_NET`)

```lin
import modbus

var client = match modbus.ModbusTcpClient.Connect("127.0.0.1", 502u16, 1000) {
	.Ok(c) => c
	.Err(err) => panic err.ToString()
}
defer { client.Close() }

let regs = match client.ReadHoldingRegisters(1u8, 0u16, 2u16) {
	.Ok(v) => v
	.Err(err) => panic err.ToString()
}
let _ = regs
```

## Public API Summary

- **Errors & Limits**: `ModbusErrorKind`, `ModbusError`, `ModbusLimits`, `ModbusExceptionName`, `NewModbusError`
- **CRC-16/MODBUS (`@NoGC`)**: `Crc16ModbusUpdate`, `Crc16Modbus`, `VerifyCrc16Modbus`
- **PDU (`@NoGC`)**: `DecodedRegisters`, `DecodedCoils`, `WriteSingleAck`, `WriteMultipleAck`, `IsSupportedFunction`, `ValidatePduHeader`, `EncodePduReadCoilsInto`, `EncodePduReadDiscreteInputsInto`, `EncodePduReadHoldingRegistersInto`, `EncodePduReadInputRegistersInto`, `EncodePduWriteSingleCoilInto`, `EncodePduWriteSingleRegisterInto`, `EncodePduWriteMultipleCoilsInto`, `EncodePduWriteMultipleRegistersInto`, `DecodePduRegisters`, `DecodePduCoils`, `DecodePduWriteSingleAck`, `DecodePduWriteMultipleAck`
- **High-Level Types**: `ModbusRequest`, `ModbusResponse`, `PackCoils`, `UnpackCoils`
- **RTU**: `RtuResponse`, `EncodeRtuRequest`, `EncodeRtuRequestWith`, `DecodeRtuResponse`, `DecodeRtuResponseWith`, `EncodeRtuReadHoldingInto`, `EncodeRtuWriteMultipleRegsInto`, `DecodeRtuRegs`
- **TCP Frame**: `MBAP_HEADER_LEN`, `MbapHeader`, `TcpResponse`, `DecodeMbapHeader`, `EncodeTcpRequest`, `EncodeTcpRequestWith`, `DecodeTcpResponse`, `DecodeTcpResponseWith`, `EncodeTcpReadHoldingInto`, `EncodeTcpWriteMultipleRegsInto`, `DecodeTcpRegs`
- **TCP Client (`HAS_NET`)**: `ModbusTcpClient` (`Connect`, `ConnectWith`, `ReadCoils`, `ReadDiscreteInputs`, `ReadHoldingRegisters`, `ReadInputRegisters`, `WriteSingleCoil`, `WriteSingleRegister`, `WriteMultipleCoils`, `WriteMultipleRegisters`, `Close`)

## Verification

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## Performance Baselines

Measured on `lin 0.20.2 | aarch64-macos | samples=5, warmup=50ms, time=200ms`:

| Benchmark | Median | +/- | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchCrc16_256B` | 7.2 us | 15.4% | 7.3 us | 34.1 MB/s | 0 B | 0 |
| `BenchEncodeRtuFc03` | 500.5 ns | 48.3% | 661.6 ns | 15.2 MB/s | 0 B | 0 |
| `BenchDecodeTcpFc03` | 1.2 us | 17.5% | 1.2 us | 20.2 MB/s | 0 B | 0 |
| `BenchRoundTripFc16` | 1.1 us | 27.0% | 1.1 us | 26.1 MB/s | 0 B | 0 |

## Known Limitations

- Does not include RS-485/RTU serial port drivers or DE/RE direction control (use the Sans-IO RTU codec with your byte stream transport).
- **`#ISSUE-048` (`Lin 0.20.2`)**: Hosted `lin check --bare` currently injects `@file:Bare` and erroneously preserves `HAS_GC=true` (fixed upstream for `0.21.0`). The CI `--bare` gate is deferred until `Lin 0.21.0`; in the meantime `src/crc16.lin`, `src/pdu.lin`, and the zero-alloc framing helpers are annotated `@NoGC` and verified with `0 B / 0 allocs/op` benchmarks.

## License

[Apache-2.0](LICENSE)
