# modbus

零依赖、纯 [Lin](https://github.com/linlang-dev/lin) 的 Sans-IO **Modbus RTU** / **Modbus TCP** 协议库。核心 `CRC-16/MODBUS` 与 PDU 编解码标注 `@NoGC` 并保持零堆分配，薄网络客户端 `ModbusTcpClient` 隔离在 `@file:When(BuildTarget.HAS_NET)` 后。

## 特性

- **纯 Lin 零依赖**：零 FFI、零 `unsafe`、零第三方包依赖。
- **Sans-IO 纯协议核**：
  - **Modbus RTU**：使用 `.rodata` `const Slice[U16]` 查表的 `@NoGC` CRC-16/MODBUS（小端低字节在前）。
  - **Modbus TCP**：7 字节 MBAP 头严格校验（`protocolId == 0`、长度边界与 `TransactionMismatch` 事务号匹配）。
- **功能码支持**：`FC01`–`FC06`、`FC15`（`0x0F`）、`FC16`（`0x10`）。
- **异常码解析**：结构化 `ModbusErrorKind.Exception(U8)` 覆盖 `0x01..0x0B`（配套 `ModbusExceptionName`）。
- **分配前硬预算**：`ModbusLimits`（`maxPduBytes = 253`、`maxRtuBytes = 256`、`maxRegs = 125`）在解码与分配前校验。
- **薄 TCP 客户端**：`ModbusTcpClient`（`HAS_NET`）复用实例级接收缓冲，并将超时映射为 `ModbusErrorKind.Timeout`。

## 快速开始

### 安装

```toml
[dependencies]
modbus = { pkg = "lin-community/modbus", version = ">=0.1.0" }
```

### Sans-IO RTU / TCP 编解码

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

match modbus.DecodeTcpResponse(tcpRespBytes.AsSlice(), 0x1234u16) {
	.Ok(res) => match res.response {
		.Registers(_, vals) => println(vals.Len())
		_ => {}
	}
	.Err(err) => println(err.kind.ToString())
}
```

### 零分配 `@NoGC` 快路径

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

### `ModbusTcpClient`（`HAS_NET`）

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

## 公开 API 概览

- **错误与预算**：`ModbusErrorKind`、`ModbusError`、`ModbusLimits`、`ModbusExceptionName`、`NewModbusError`
- **CRC-16/MODBUS（`@NoGC`）**：`Crc16ModbusUpdate`、`Crc16Modbus`、`VerifyCrc16Modbus`
- **PDU 核（`@NoGC`）**：`DecodedRegisters`、`DecodedCoils`、`WriteSingleAck`、`WriteMultipleAck`、`IsSupportedFunction`、`ValidatePduHeader`、`EncodePduReadCoilsInto`、`EncodePduReadDiscreteInputsInto`、`EncodePduReadHoldingRegistersInto`、`EncodePduReadInputRegistersInto`、`EncodePduWriteSingleCoilInto`、`EncodePduWriteSingleRegisterInto`、`EncodePduWriteMultipleCoilsInto`、`EncodePduWriteMultipleRegistersInto`、`DecodePduRegisters`、`DecodePduCoils`、`DecodePduWriteSingleAck`、`DecodePduWriteMultipleAck`
- **高层类型**：`ModbusRequest`、`ModbusResponse`、`PackCoils`、`UnpackCoils`
- **RTU 帧**：`RtuResponse`、`EncodeRtuRequest`、`EncodeRtuRequestWith`、`DecodeRtuResponse`、`DecodeRtuResponseWith`、`EncodeRtuReadHoldingInto`、`EncodeRtuWriteMultipleRegsInto`、`DecodeRtuRegs`
- **TCP 帧**：`MBAP_HEADER_LEN`、`MbapHeader`、`TcpResponse`、`DecodeMbapHeader`、`EncodeTcpRequest`、`EncodeTcpRequestWith`、`DecodeTcpResponse`、`DecodeTcpResponseWith`、`EncodeTcpReadHoldingInto`、`EncodeTcpWriteMultipleRegsInto`、`DecodeTcpRegs`
- **TCP 客户端（`HAS_NET`）**：`ModbusTcpClient`（`Connect`、`ConnectWith`、`ReadCoils`、`ReadDiscreteInputs`、`ReadHoldingRegisters`、`ReadInputRegisters`、`WriteSingleCoil`、`WriteSingleRegister`、`WriteMultipleCoils`、`WriteMultipleRegisters`、`Close`）

## 本地验证

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## Performance Baselines（性能基线）

测试环境：`lin 0.20.2 | aarch64-macos | samples=5, warmup=50ms, time=200ms`

| 基准项 | 中位数 | 波动 | 均值 | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchCrc16_256B` | 7.2 us | 15.4% | 7.3 us | 34.1 MB/s | 0 B | 0 |
| `BenchEncodeRtuFc03` | 500.5 ns | 48.3% | 661.6 ns | 15.2 MB/s | 0 B | 0 |
| `BenchDecodeTcpFc03` | 1.2 us | 17.5% | 1.2 us | 20.2 MB/s | 0 B | 0 |
| `BenchRoundTripFc16` | 1.1 us | 27.0% | 1.1 us | 26.1 MB/s | 0 B | 0 |

## Known Limitations（已知限制）

- 不含 RS-485/RTU 串口驱动与方向控制（DE/RE）；串口场景可将字节流接入 Sans-IO RTU 编解码接口。
- **`#ISSUE-048`（`Lin 0.20.2`）**：宿主机执行 `lin check --bare` 仍会注入 `@file:Bare` 并误保持 `HAS_GC=true`（上游已修复待 `0.21.0` 发布）。当前暂不启用 `--bare` CI 门禁，核心 `src/crc16.lin`、`src/pdu.lin` 及零分配帧接口已标注 `@NoGC` 并通过 `0 B / 0 allocs/op` 基准验证。

## 许可证

[Apache-2.0](LICENSE)
