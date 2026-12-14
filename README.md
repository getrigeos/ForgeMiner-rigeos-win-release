# ForgeMiner-rigeos-win-release

Official RigeOS Windows R-scripts wrapper repository for [ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner/releases).

## Overview

- **Upstream files**: Byte-for-byte unmodified `forge.exe`, `neb-datasets.bin`, and `README.txt` from the official ForgeMiner Windows release (`0xHashRaptor/ForgeMiner`).
- **R-scripts v1 wrapper**: `R-config.wsf`, `R-run.wsf`, `R-stats.wsf` (queries ForgeMiner's read-only loopback HTTP API `/summary` on `127.0.0.1`).
- **Extra arguments**: All flight sheet extra arguments (`extra_args` / `user_config`) are forwarded verbatim to `forge.exe` (except overclock/fan/temperature/API flags managed by RigeOS Win Client), so future miner flags and tuning options work without modifying the wrapper.
- **Business arguments live in the flight sheet** (since `2.1.4-r1`): if `user_config` contains a business argument listed in `runtime.json` `business_args` (algorithm `--algorithm/--algo/-a`, pools `--pool/-o`, wallet `--wallet/-w/-u`, `--worker`, password `--password/--pass/-p`, devices `--gpu/--devices/-d`, exact name or `name=value`), R-config no longer generates that group. `reserved_args` only blocks technical wiring (`--api*`), overclock/fan/temperature flags and print-and-exit flags (`--help`, `--version`). With RigeOS Win Client that sends `worker_in_login`, `--wallet` is always the account and `--worker` is sent only when the worker is not empty; older clients keep the previous behaviour.
- **Supported coins**: `PROX` (`PROXIMA`), `QUAN` (`QTC`), `PEARL` (`PRL`), `NEB`, `NOID`, `RVN`, `QUAI`, `XNA`, `XEL`, `CFX`, `ZANO`, `CSD`, `BTX`, `CYTX`, `QBC`.
- **Pool recommendation (InnovLab / failover)**: Always configure multiple failover hostnames in `pool_urls` with `stratum+ssl://`. For InnovLab Pool (`innovlab.cc`), separate **HK** and **EU** flight sheets and place **low-latency `fast-*` endpoints first, DDoS-protected endpoints after**. See ready-made sheets in [rigeos-win-flysheet](https://github.com/getrigeos/rigeos-win-client/tree/main/rigeos-win-flysheet).

## Build & Verify

Requires [rigeos-win-miner-sdk](https://github.com/getrigeos/rigeos-win-miner-sdk) (`>= 1.1.0`) and Python 3.9+.

```sh
python3 pack.py --sdk ../rigeos-win-miner-sdk --output dist
```

## Example Flight Sheet (PROX / InnovLab HK)

```json
{
  "name": "PROX.ForgeMiner.innovlab.win.hk.2.1.4-r1",
  "coin": "PROX",
  "items": [
    {
      "miner": "custom",
      "pool_urls": [
        "stratum+ssl://fast-hk1.innovlab.cc:19701",
        "stratum+ssl://fast-hk2.innovlab.cc:19701",
        "stratum+ssl://hk.innovlab.cc:19701"
      ],
      "miner_config": {
        "miner": "ForgeMiner",
        "software_version": "2.1.4-r1",
        "install_url": "https://github.com/getrigeos/ForgeMiner-rigeos-win-release/releases/download/v2.1.4-r1/ForgeMiner-rigeos-win-2.1.4-r1.zip",
        "algo": "prox",
        "cuda": true,
        "cpu": false,
        "opencl": false,
        "template": "%WAL%.%WORKER_NAME%",
        "url": "stratum+ssl://fast-hk1.innovlab.cc:19701",
        "pass": "x"
      }
    }
  ]
}
```

---

## 中文说明

本仓库用于将 [ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner/releases) 官方 Windows 发布封装为 RigeOS Win Client R-scripts v1 矿工包。

- **官方原版二进制**：`forge.exe`、`neb-datasets.bin` 与 `README.txt` 均逐字节取自官方 Windows release，不做任何修改。
- **完整附加参数透传**：飞行表中的附加参数（`extra_args` / `user_config`）均原样透传给矿工，仅拦截由客户端统一托管的超频、风扇、温控与本地 API 端口参数；后续矿工升级时，用户通常只需更新飞行表中的下载链接与版本号即可继续使用。
- **业务参数写在飞行表里**（自 `2.1.4-r1` 起）：`user_config` 里写了 `runtime.json` 的 `business_args` 中某组业务参数（算法 `--algorithm/--algo/-a`、矿池 `--pool/-o`、钱包 `--wallet/-w/-u`、`--worker`、口令 `--password/--pass/-p`、设备 `--gpu/--devices/-d`，精确参数名或 `名=值`），R-config 就不再生成该组。`reserved_args` 只拦技术接线（`--api*`）、超频/风扇/温控参数和只打印信息就退出的参数（`--help`、`--version`）。配合会下发 `worker_in_login` 的 RigeOS Win Client 时，`--wallet` 一律发账户本身，worker 非空才单独发 `--worker`；旧客户端保持原有行为。
- **支持币种**：`PROX`（`PROXIMA`）、`QUAN`（`QTC`）、`PEARL`（`PRL`）、`NEB`、`NOID`、`RVN`、`QUAI`、`XNA`、`XEL`、`CFX`、`ZANO`、`CSD`、`BTX`、`CYTX`、`QBC`。
- **矿池推荐规范**：建议在 `pool_urls` 中配置多个域名作为故障切换备用并优先使用 `stratum+ssl://`；若使用 InnovLab 矿池，请按 **HK / EU 分区域**建表，且有 `fast-*` 节点的币种保持 **`fast` 节点在前、高防节点在后**。现成飞行表见 [rigeos-win-flysheet](https://github.com/getrigeos/rigeos-win-client/tree/main/rigeos-win-flysheet)。
- **需配合 [RigeOS Win Client](https://github.com/getrigeos/rigeos-win-client/releases) 使用。**
