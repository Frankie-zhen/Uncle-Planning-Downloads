# 嘴欠叔叔搞备件 · 单机版

用于个人备件需求预测、库存规划与采购申请。应用和数据库在本机运行，首次启动即可免费试用 30 天，无需注册或输入授权码。

## 下载 1.0.1

| 系统 | 下载 | 解压后启动 |
| --- | --- | --- |
| Windows 64 位（Intel / AMD） | [Windows x64](https://github.com/Frankie-zhen/Uncle-Planning-Downloads/releases/download/v1.0.1/UnclePlanning-Windows-x64.zip) | `UnclePlanning.exe` |
| Mac（Apple 芯片） | [macOS ARM64](https://github.com/Frankie-zhen/Uncle-Planning-Downloads/releases/download/v1.0.1/UnclePlanning-macOS-arm64.zip) | `UnclePlanning` |

[SHA-256 校验文件](https://github.com/Frankie-zhen/Uncle-Planning-Downloads/releases/download/v1.0.1/SHA256SUMS.txt) · [发行说明](https://github.com/Frankie-zhen/Uncle-Planning-Downloads/releases/tag/v1.0.1)

### 1.0.1 更新内容

- 新增「配置 → 订单类型配置」。需求查询显示自定义名称，按原始编码筛选。「全部」保留汇总查询。配置保存在当前浏览器中。
- 全网 AFR 计算结合装机和订单设备记录，区分待核对数据与零用料。仅在订单中发现的漏登设备，其台年只计入全网口径。
- 预测计算页更名为「全局预测」，移除旧定时预测的预设入口，保留手动计算、参数设置和版本记录。

升级前请先导出数据备份，退出旧版后将新版完整解压到新目录。同一系统用户下沿用原数据和授权，更新不会重置 30 天试用期。请保留原有数据目录。

软件未经发行商数字签名或 Apple 公证。系统可能提示来源未知或阻止运行。请核实来源并遵循所在单位的软件使用规定。

## 第一次使用

1. 完整解压到本机，保留同目录下的资源文件。无需另装 Python。
2. 启动后，默认浏览器会打开 [本机工作台](http://127.0.0.1:18731/)。运行时请保留终端窗口。关闭浏览器后可以重新访问该地址。退出程序请在终端按 Ctrl+C。
3. 在工作台打开「首次使用指南」，先维护仓库和基础数据，再导入历史需求和库存。建议先用样例数据熟悉流程，重要业务决策请人工复核。

## 试用与授权

- 免费试用从第一次启动起计算，最后 7 天显示提醒。到期后暂停业务功能，仍可激活和导出数据备份。
- 展开菜单，点击顶部授权状态，复制设备码，私下交给向你提供软件的授权方。请勿在公开讨论中发布设备码、授权码或业务数据。
- 收到授权码后粘贴到授权页，选择「激活本机」。支持半年、一年和永久授权。有限期授权从签发时开始计算。更换电脑或重装系统可能需要重新授权。
- 授权在本机离线校验，使用设备标识的摘要和本地时间记录。请保持系统时间准确。

## 数据与备份

在授权页选择「导出数据备份（ZIP）」。备份包含数据库和附件，可能涉及敏感数据，请单独妥善保存。迁移前请先退出程序，保留现有数据副本。

| 系统 | 默认数据目录 |
| --- | --- |
| Windows | `%LOCALAPPDATA%\UnclePlanningPersonal\data` |
| macOS | `~/Library/Application Support/UnclePlanningPersonal/data` |

© 2026 Frankie-zhen。保留所有权利。详见[版权声明](COPYRIGHT.md)。
