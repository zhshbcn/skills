---
name: typer-demo-tools
description: 命令行工具集 typer-demo：时间戳与时区换算（timestamp）、二维码生成（qrcode）、测试数据造数（randdata：手机号/身份证/银行卡/姓名）、区县级实况天气并发查询（weather，高德数据）。当用户需要时间戳转换、日期计算、时区换算、生成二维码、造测试数据/样例数据、查询天气气温时使用。
---

# typer-demo 工具集

四个工具都在 `typer-demo` 命令下（所在目录已在用户 `Path` 中），全部支持 `--json`
结构化输出与退出码（0=成功，1=任一失败）。时间、校验位这类 LLM 心算不可靠的内容，
一律用工具而不是自己算。

## 前置检查

- `typer-demo` 命令不存在（不在 PATH 中）时，**不要猜测或拼造路径**，告知用户：
  工具来自 https://github.com/zhshbcn/typer-demo （`build.ps1` 一键打包），
  需把 exe 所在目录（默认 `dist\`）加入用户 `Path` 并重开终端
- `weather` 还需要高德 API key：`AMAP_API_KEY` 环境变量未设置时，提示用户执行
  `setx AMAP_API_KEY "高德key"` 并重开终端（其余三个工具无需任何 key）

## timestamp — 时间戳/日期换算

```powershell
typer-demo timestamp                          # 当前时间（Unix 秒/毫秒、ISO、周几）
typer-demo timestamp 1764666000               # 时间戳 → 时间（秒/毫秒自动识别）
typer-demo timestamp "2026-12-02 15:30:00"    # 时间字符串 → 时间戳
typer-demo timestamp <值> --tz America/New_York  # 任意 IANA 时区换算
```

- 支持格式：`2026-12-02 15:30:00`、`2026-12-02`、ISO 8601、`20261202`；naive 时间按本地时区解释
- JSON 关键字段：`unix_seconds`/`unix_ms`、`iso_utc`、`iso_target`、`human`（含周几）、`tz`、`mode`（now/from_unix/from_datetime）
- 凡涉及"X 天后是几号、周几、两个时间差"的计算，用本工具，禁止心算

## qrcode — 二维码生成

```powershell
typer-demo qrcode "https://example.com"                # 终端 ASCII 渲染
typer-demo qrcode "内容" -o qr.png                     # 保存 PNG
typer-demo qrcode "内容" -o qr.png --ecc H             # 纠错级别 L/M/Q/H
```

- JSON 模式只输出元数据（`output`/`version`/`modules`/`ecc`），不含 ASCII 图
- `-o` 写文件失败（路径不存在/无权限）会以 exit 1 报错，错误信息可直接转述

## randdata — 测试数据生成

```powershell
typer-demo randdata                                    # 默认 phone × 5
typer-demo randdata -T phone,idcard,bankcard,name -n 10
typer-demo randdata -T all -n 20 --json
```

- 类型：`phone`（真实在用号段）/ `idcard`（GB11643 校验位正确）/ `bankcard`（Luhn 通过）/ `name`（中文姓名）；`all` = 全部
- 生成的是**格式合法的假数据**，适合测试用例造数；JSON 结构：`{"types": [...], "count": n, "data": {"phone": [...], ...}}`
- `--count` 上限 1000；未知类型会 exit 1 并列出支持的类型

## weather — 区县级实况天气（高德）

```powershell
typer-demo weather 海淀区                        # 单地址
typer-demo weather 海淀区 浦东新区 天河区         # 多地址并发（空格分隔）
```

- 地址精确到区县效果最好；同名地名（如"朝阳"、"鼓楼"）务必加城市前缀，如 `北京市朝阳区`、`南京市鼓楼区`
- JSON 结构：`{"total": n, "failed": n, "results": [...]}`；`ok: true` 项含 `location`（实际定位到的区县）、`description`、`temperature`（°C）、`humidity`（%）、`wind_direction`/`wind_power`、`report_time`（数据发布时间，向用户注明时效）；`ok: false` 项带 `error`，转述即可，多城查询时只报失败的
- 顶层 `error` 字段出现（无 `results`）→ 缺 API key，按前置检查引导用户
- 高德对解析不了的地址会模糊匹配到真实地名（如"不存在XYZ"→ 正镶白旗），展示以 `location` 为准，发现与用户意图不符要指出
