# 宁波三柯液压 · WorkBuddy Skill

> 宁波三柯液压（三柯精密机械）产品资料查询与选型助手 —— 可直接安装的 WorkBuddy Skill。

**[下载安装包 v1.0.0](https://github.com/zhaomengwangmin/ningbo-sannke-hydraulic-skill/releases/latest)** · 一个自包含的 WorkBuddy 技能包，把《2024 堵头技术选型手册》与《2021 三柯标准管接头及总成产品样本》两份原厂资料完整消化为可检索的结构化数据。安装后，用自然语言提问即可完成堵头、管接头、软管总成的型号查询与选型，每次回答末尾自动展示企业联系方式。

## 功能

- **产品查询**：堵头全系列（ED 胶垫 / O 型圈 / ORFS / 锥管 / 组合垫 / 60° 锥 / 磁堵 / 球堵等）、管接头、软管/硬管总成、油缸配件、快速接头。
- **选型支持**：按密封形式、材料、螺纹规格锁定型号，提供尺寸表、扭矩、品牌互换参照（EATON / PARKER / HANSA FLEX 等）。
- **图纸调出**：按型号定位并渲染原厂样本对应单页（默认只展示所查产品单页）。
- **联系方式**：每次响应末尾强制展示固定的联系方式卡片。

## 安装

### 方式一：一键安装（推荐）

| 系统 | 操作 |
|---|---|
| Windows | 下载 [install-sannke-skill.bat](https://github.com/zhaomengwangmin/ningbo-sannke-hydraulic-skill/releases/download/v1.0.0/install-sannke-skill.bat)，双击运行 |
| macOS / Linux | 下载 [install-sannke-skill.sh](https://github.com/zhaomengwangmin/ningbo-sannke-hydraulic-skill/releases/download/v1.0.0/install-sannke-skill.sh)，执行 `bash install-sannke-skill.sh` |

脚本会自动把技能写入 `<用户主目录>/.workbuddy/skills/宁波三柯液压/`，完成后重启 WorkBuddy 即可。

### 方式二：手动安装

下载 [sannke-skill.zip](https://github.com/zhaomengwangmin/ningbo-sannke-hydraulic-skill/releases/download/v1.0.0/sannke-skill.zip)，解压后放入 `<用户主目录>/.workbuddy/skills/`，确保目录结构为：

```
~/.workbuddy/skills/宁波三柯液压/
├── SKILL.md
└── references/ ...
```

重启 WorkBuddy 生效。

### 方式三：直接克隆

```bash
git clone https://github.com/zhaomengwangmin/ningbo-sannke-hydraulic-skill.git sannke-skill
cp -r sannke-skill/宁波三柯液压 ~/.workbuddy/skills/
```

## 使用示例

- 「M14 的碳钢 ED 密封堵头有哪些型号？」
- 「EM14 的尺寸和拧紧扭矩是多少？」
- 「ORFS 平面密封堵头对应派克什么型号？」
- 「帮我调出 EM14 的图纸页」

## 目录结构

```
宁波三柯液压/
├── SKILL.md                        # 技能主文件（含强制展示规则与查询工作流）
├── README-安装说明.md              # 安装与使用说明
└── references/
    ├── 00-联系方式与公司信息.md
    ├── 01-堵头产品目录.md
    ├── 02-管接头及总成产品目录.md
    ├── 03-技术参考资料.md
    ├── README.md
    └── source/                     # 两份原厂资料的完整文本提取件（尺寸表已修复数字乱码）
```

## 数据说明

- 原厂 PDF 中的数字采用自定义字体编码（Unicode 私有区 U+F6B1–U+F6BA），已通过字体映射精确还原为 0–9，`source/` 中的提取件为数字准确的全文。
- 样本中的尺寸为产品安装尺寸，非带公差的加工图；如需正式工程图（CAD/DXF），请向原厂索取。
- 本仓库仅做资料结构化整理，便于选型查询。原始 PDF 因体积较大（约 105 MB）未随包分发。

## 联系方式

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  宁波三柯液压 · SANNKE
  三柯精密机械（宁波）有限公司
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  电话 Tel     186 5828 3721
  邮箱 E-mail  nancy@sannke.com
  网址 Web     www.sannke.com
  传真 Fax     86-574-62975485
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```
