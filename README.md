
# 循环载具 IoT 物流管理平台 · Returnable-Item IoT Logistics Platform

[English](#english) | [中文](#中文)

---

## 中文

> 面向循环载具（料架、周转箱、托盘等）的物联网物流管理平台，通过硬件标签与终端接入，实现资产台账、定位监控、轨迹回放、周转流转与告警统计的闭环管理。

### 在线演示 Demo
  演示地址：有意向的人私聊后你再单独给地址和只读账号
  演示账号：有意向的人私聊后你再单独给地址和只读账号
- 说明：演示账号为只读权限，页面数据均为虚构样例，不可修改或删除。

### 功能模块 Features
- 资产台账（料架台账）— Asset / rack register
- 厂区管理（厂区仓库）— Factory & warehouse management
- 标签管理（硬件标签）— Tag management (IoT hardware tags)
- 地图监控（实时打点）— Map monitoring (live positioning)
- 轨迹回放 — Track playback & history replay
- 流转管理（周转记录）— Circulation & turnover records
- 告警中心 — Alert center
- 告警规则 — Alert rules
- 终端配置（配置下发）— Terminal/device configuration & pushdown
- 报文日志（原始报文）— Raw message log
- 数据看板（总览仪表盘）— Dashboard
- 统计报表 — Reports & statistics

### 技术栈 Tech Stack
- 后端 Backend：Java · Spring Boot · RuoYi-Vue-Plus
- 前端 Frontend：Vue 3 · TypeScript · Element Plus（plus-ui）
- 数据库 Database：MySQL · Redis
- 设备接入 IoT Access：MQTT（上行 / 下行主题）+ HTTP 报文接入接口
- 任务调度 Scheduling：SnailJob

### 界面截图 Screenshots
![登录 login](screenshots/login.png)
![数据看板 home](screenshots/home.png)
![厂区 Map](screenshots/cq.png)
![警告中心 Track](screenshots/JG.png)
![资产台账 Rack](screenshots/zctz.png)


### 获取源码 / 商务授权 Source Code & Licensing
本项目完整源码未在本仓库公开。如需购买源码授权、二次开发或部署交付，请联系：

邮箱 Email：[markyang9527@outlook.com]
微信 WeChat：erp95271314

授权方式：一次性买断 / 按项目授权，具体条款私聊沟通。
Licensing: one-time buyout or per-project license; terms negotiated privately.

### 版权声明 Copyright
Copyright © 2026 `[你的名字 / 公司名]`

- 未经书面授权，禁止复制、转售、公开传播本项目的源码、界面设计与文档。
- 演示数据均为虚构，不代表任何真实商户、设备或交易。
- 本项目按“现状”提供，作者不承担因使用本系统产生的业务与法律责任。

---

## English

> An IoT logistics platform for returnable transit items (racks, totes, pallets, etc.). Hardware tags and terminals feed into the system to close the loop across asset register, positioning, track replay, circulation and alert statistics.

### Live Demo
- Demo URL: For those interested, please send me a private message, and then I will provide you with the address and read-only account separately
  Demo account: For those interested, please send me a private message, and then I will provide you with the address and read-only account separately
- Note: the demo account is read-only; all data is fictitious sample data and cannot be modified or deleted.

### Features
- Asset / rack register
- Factory & warehouse management
- Tag management (IoT hardware tags)
- Map monitoring (live positioning)
- Track playback & history replay
- Circulation & turnover records
- Alert center
- Alert rules
- Terminal/device configuration & pushdown
- Raw message log
- Dashboard
- Reports & statistics

### Tech Stack
- Backend: Java · Spring Boot · RuoYi-Vue-Plus
- Frontend: Vue 3 · TypeScript · Element Plus (plus-ui)
- Database: MySQL · Redis
- IoT Access: MQTT (uplink / downlink topics) + HTTP ingest endpoint
- Scheduling: SnailJob

### Screenshots
![登录 login](screenshots/login.png)
![数据看板 home](screenshots/home.png)
![厂区 Map](screenshots/cq.png)
![警告中心 Track](screenshots/JG.png)
![资产台账 Rack](screenshots/zctz.png)

### Source Code & Licensing
The full source code is not published in this repository. To purchase a source license, request custom development, or arrange deployment, please contact:

- Email: `[ markyang9527@outlook.com]`
- WeChat: erp95271314

Licensing: one-time buyout or per-project license; terms negotiated privately.

### Disclaimer & Copyright
Copyright © 2026 `[your name / company]`

- Unauthorized copying, resale, or public redistribution of the source code, UI design, and documentation is prohibited.
- All demo data is fictitious and does not represent any real business, device or transaction.
- This project is provided "as-is". The author is not liable for any business or legal consequences arising from its use.
