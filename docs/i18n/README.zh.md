<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:34:06Z | f70752435611 -->
<div dir="ltr" lang="zh-CN" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / geo-maps" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/geo-maps" />
  <meta itemprop="programmingLanguage" content="GeoJSON (176 files, 6.21 MB, 9,386 MultiPolygon features), QGIS 3.26.0 QMD XML Metadata (176 files)" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="zh-CN" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**官方语言 (7/7)：** [English](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/docs/i18n/README.ja.md)
> **Governance Role (`3d-spatial-unity` · `REPO-027`):** **梅塔朗元宇宙世界 (MetaRang)** 官方 100% 离线主权开源地理空间多边形档案库（`356` 个受管文件：包含 `176` 个总计 `6.21 MB` 的 `.geojson` 要素集合、`9,386` 个 `MultiPolygon` 地块几何体，以及 1:1 配对的 `176` 个 QGIS `3.26.0` `.qmd` XML 元数据文件）。完整覆盖**阿丽亚娜岛**（`ar-`）用地分区（`Airport`、`Park`、`Tejari`）及 4 座 3D 塔楼共 `111` 个独立楼层（`ArianaTower F1..F40`、`OneTower F0..F51`、`ZeroTower F1..F12`、`MiddleTower F1..F7`）。深度审计揭示两项高危数据阻塞：`174/176` 个文件采用投影坐标 `EPSG:32640`（UTM 40N 米制），违反 RFC 7946 WGS84 标准；根目录 `124` 个遗留文件与 `Earh/AryanaIsland/` 呈字节级 SHA-256 重复。
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / geo-maps`（离线主权地理空间多边形与 3D 塔楼分层 GeoJSON 档案库）

**梅塔朗元宇宙世界 (MetaRang)** 官方 100% 离线主权开源地理空间多边形档案库（`356` 个受管文件：包含 `176` 个总计 `6.21 MB` 的 `.geojson` 要素集合、`9,386` 个 `MultiPolygon` 地块几何体，以及 1:1 配对的 `176` 个 QGIS `3.26.0` `.qmd` XML 元数据文件）。完整覆盖**阿丽亚娜岛**（`ar-`）用地分区（`Airport`、`Park`、`Tejari`）及 4 座 3D 塔楼共 `111` 个独立楼层（`ArianaTower F1..F40`、`OneTower F0..F51`、`ZeroTower F1..F12`、`MiddleTower F1..F7`）。深度审计揭示两项高危数据阻塞：`174/176` 个文件采用投影坐标 `EPSG:32640`（UTM 40N 米制），违反 RFC 7946 WGS84 标准；根目录 `124` 个遗留文件与 `Earh/AryanaIsland/` 呈字节级 SHA-256 重复。

> **安全与公开仓库声明：** 严禁在公开分支、Issue 或 Pull Request 中提交生产凭证、数据库密码、签名密钥、`.env` 机密或明文令牌。请严格按照 `SECURITY.md` 进行机密漏洞披露。

---

## 1. 架构角色与四维治理分类 (4D Taxonomy)

**梅塔朗元宇宙世界 (MetaRang)** 官方 100% 离线主权开源地理空间多边形档案库（`356` 个受管文件：包含 `176` 个总计 `6.21 MB` 的 `.geojson` 要素集合、`9,386` 个 `MultiPolygon` 地块几何体，以及 1:1 配对的 `176` 个 QGIS `3.26.0` `.qmd` XML 元数据文件）。完整覆盖**阿丽亚娜岛**（`ar-`）用地分区（`Airport`、`Park`、`Tejari`）及 4 座 3D 塔楼共 `111` 个独立楼层（`ArianaTower F1..F40`、`OneTower F0..F51`、`ZeroTower F1..F12`、`MiddleTower F1..F7`）。深度审计揭示两项高危数据阻塞：`174/176` 个文件采用投影坐标 `EPSG:32640`（UTM 40N 米制），违反 RFC 7946 WGS84 标准；根目录 `124` 个遗留文件与 `Earh/AryanaIsland/` 呈字节级 SHA-256 重复。

| 治理维度 | 源码实证核验值 | 权威规范参考 |
| :--- | :--- | :--- |
| **Repository ID & Package** | `REPO-027` · `WORLD-OF-METARANG/geo-maps` · `Metaverse-Rang-Geographical-Maps` (v`1.0.0`) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 1 — Science Branch** | `3d-spatial-unity` (Geospatial Polygon & 3D Tower Floor Archive) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 2 — Execution Plane** | `Spatial-Unity-GIS` (`declarative-schema-or-ci`) | `repo-topology/topology/repos.json` |
| **Dimension 3 — Criticality Tier** | `Tier-2-Core-Domain` | `executive-specs/architecture/org-40-taxonomy.json` |
| **Dimension 4 — Audit Version & Readiness** | `AUDIT-v2026.12.19-R3` · **`86%`** | `audit-engine` Forensic Vault |
| **Baseline Commit SHA (`origin/main`)** | `45114abc79b801ee7a3ccc1b6b4adaaf7e85c334` | `git rev-parse origin/main` |
| **Codebase Footprint** | **`356`** tracked files (`176` `.geojson` + `176` `.qmd` + `4` governance files) · **`9,386`** `MultiPolygon` features (`7,527` canonical + `1,859` duplicates) | Direct AST & Git scan of `origin/main` |
| **Indexed Symbols / Datasets** | **`16`** indexed symbols & geospatial artifacts | `code-graph/snapshots/repos/geo-maps.symbols.json` |
| **Offline-Sovereignty GIS Posture** | `SOVEREIGN_RAW_DATA_REQUIRES_CRS_NORMALIZATION` · `0` external URLs · `174/176` projected `EPSG:32640` vs `2/176` `CRS84` | `audit-engine` Stage `stage7b-gis` |
| **License & Ownership** | `AGPL-3.0-only` · CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **Atomic-Lock Peers** | `map-web`, `map-api`, `core-microservices`, `world-3d-client`, `ci-actions` | Cross-repo dependency mesh |
| **Primary Domains & Bale Group** | `map.metarang.com`, `world.metarang.com` · `repo:geo-maps` (`team_chat_id: 4677517077`) | `github-bale-router/kv-seed.json` |

---

## 2. 跨仓库架构与离线主权 GIS 拓扑

### 2.1 跨仓库依赖与影响半径流程图

```mermaid
flowchart LR
    QGIS["GIS Authoring (QGIS 3.26.0 / DXF Import)"] -->|".geojson + .qmd (10 Parcel Fields)"| GEO["geo-maps (356 files · 6.21 MB)"]
    GEO -->|"Canonical Tree (228 files · 7,527 features)"| EARH["Earh/AryanaIsland/{Airport,Park,Tejari,4 Towers}"]
    GEO -->|"Duplicate Root Tree (124 files · SEC-GM-02)"| LEG["{airport,aryana-tower,middle-tower,park,tejari,zero-tower}/"]
    EARH -->|"P0 Reproject EPSG:32640 -> EPSG:4326 (MR-GM-01)"| TIP["Tippecanoe / ogr2ogr -> PMTiles z0..z20 & PostGIS"]
    TIP -->|"Offline Vector Tiles"| API["map-api -> map-web / app-reactjs / web-nextjs"]
    EARH -->|"Parcel & Tower Floor Polygons"| CORE["core-microservices (features-service) & world-3d-client"]
```

### 2.2 空间运行时、矢量瓦片与离线自治交互时序图

```mermaid
sequenceDiagram
    participant GIS as GIS Engineer (QGIS)
    participant Repo as geo-maps (PR + ci-actions@v2)
    participant Val as Planned RFC 7946 Validator (MR-GM-01)
    participant Tiler as Tippecanoe PMTiles Builder (MR-GM-02)
    participant API as map-api (Offline Local Archive)
    GIS->>Repo: Submit WGS84 GeoJSON + UTF-8 QMD for region (ar-, qa31, to11)
    Repo->>Val: Validate RFC 7946 EPSG:4326, 10 parcel fields, 0 duplicates, valid QMD XML
    Val-->>Repo: PASS (SHA-256 manifest generated)
    Repo->>Tiler: Compile canonical Earth/ GeoJSON layers to z0..z20 .pmtiles
    Tiler-->>API: Publish immutable offline parcel tile archive (zero external CDN)
```

---

## 3. 代码库解剖与完整导出符号矩阵 (AST)

### 3.1 经代码实证的仓库目录结构

```text
geo-maps/
├── .github/
│   ├── CODEOWNERS                      # Canonical @hosseinqadiri ownership
│   └── workflows/metarang-core.yml     # ci-actions@v2 caller (needs: [governance] drift -> SEC-GM-04)
├── Earh/                               # Canonical tree (typo -> SEC-GM-02: rename to Earth/) · 228 files, 7,527 features
│   └── AryanaIsland/
│       ├── Airport/                    # airport.{geojson,qmd} — ONLY WGS84 CRS84 dataset (1 feature)
│       ├── ArianaTower/                # ArianaTower_F1..F40.{geojson,qmd} — 40 floors (EPSG:32640)
│       ├── MiddleTower/                # MiddleTower_F1..F7.{geojson,qmd} — 7 floors (EPSG:32640)
│       ├── OneTower/                   # TowerOne_F0..F51.{geojson,qmd} — 52 floors (EPSG:32640; F0.qmd non-UTF-8 -> SEC-GM-03)
│       ├── Park/                       # park.{geojson,qmd} (EPSG:32640)
│       ├── Tejari/                     # tejari.{geojson,qmd} (EPSG:32640)
│       └── ZeroTower/                  # ZeroTower_F1..F12.{geojson,qmd} — 12 floors (EPSG:32640)
├── airport/                            # 2 files (100% SHA-256 duplicate of Earh/AryanaIsland/Airport -> SEC-GM-02)
├── aryana-tower/                       # 80 files (100% SHA-256 duplicate of Earh/AryanaIsland/ArianaTower)
├── middle-tower/                       # 14 files (100% SHA-256 duplicate of Earh/AryanaIsland/MiddleTower)
├── park/                               # 2 files (100% SHA-256 duplicate of Earh/AryanaIsland/Park)
├── tejari/                             # 2 files (100% SHA-256 duplicate of Earh/AryanaIsland/Tejari)
├── zero-tower/                         # 24 files (100% SHA-256 duplicate of Earh/AryanaIsland/ZeroTower)
├── LICENSE                             # GNU AGPL-3.0-only
└── README.md                           # 7-language synchronized documentation
```

### 3.2 导出符号、HTTP 路由与地理空间数据集清单

Full `16`-entry snapshot is archived in `WORLD-OF-METARANG/code-graph/snapshots/repos/geo-maps.symbols.json`:

| 符号 / 路由 / 数据集 | 类别 | 源文件与行号 |
| :--- | :--- | :--- |
| `MetaRang Unified Governance & CI` | `workflow` | `.github/workflows/metarang-core.yml:5` |
| `Dataset::Earh/AryanaIsland/Airport (1 layer · CRS84)` | `geojson_dataset` | `Earh/AryanaIsland/Airport/airport.geojson:1` |
| `Dataset::Earh/AryanaIsland/ArianaTower (40 floors · EPSG:32640)` | `geojson_dataset` | `Earh/AryanaIsland/ArianaTower/ArianaTower_F1.geojson:1` |
| `Dataset::Earh/AryanaIsland/MiddleTower (7 floors · EPSG:32640)` | `geojson_dataset` | `Earh/AryanaIsland/MiddleTower/MiddleTower_F1.geojson:1` |
| `Dataset::Earh/AryanaIsland/OneTower (52 floors · EPSG:32640)` | `geojson_dataset` | `Earh/AryanaIsland/OneTower/TowerOne_F0.geojson:1` |
| `Dataset::Earh/AryanaIsland/Park (1 layer · EPSG:32640)` | `geojson_dataset` | `Earh/AryanaIsland/Park/park.geojson:1` |
| `Dataset::Earh/AryanaIsland/Tejari (1 layer · EPSG:32640)` | `geojson_dataset` | `Earh/AryanaIsland/Tejari/tejari.geojson:1` |
| `Dataset::Earh/AryanaIsland/ZeroTower (12 floors · EPSG:32640)` | `geojson_dataset` | `Earh/AryanaIsland/ZeroTower/ZeroTower_F1.geojson:1` |
| `LegacyDuplicate::airport (1 file · SHA-256 dup)` | `geojson_dataset` | `airport/airport.geojson:1` |
| `LegacyDuplicate::aryana-tower (40 files · SHA-256 dup)` | `geojson_dataset` | `aryana-tower/F1.geojson:1` |
| `LegacyDuplicate::middle-tower (7 files · SHA-256 dup)` | `geojson_dataset` | `middle-tower/F1.geojson:1` |
| `LegacyDuplicate::park (1 file · SHA-256 dup)` | `geojson_dataset` | `park/park.geojson:1` |
| `LegacyDuplicate::tejari (1 file · SHA-256 dup)` | `geojson_dataset` | `tejari/tejari.geojson:1` |
| `LegacyDuplicate::zero-tower (12 files · SHA-256 dup)` | `geojson_dataset` | `zero-tower/F1.geojson:1` |
| `ParcelSchema::{id,owner,karbari,Region,stability,rgb,density,date,area,address}` | `property_schema` | `Earh/AryanaIsland/ArianaTower/ArianaTower_F1.geojson:5` |
| `QGISMetadataSidecar::*.qmd (176 XML files)` | `qmd_metadata` | `Earh/AryanaIsland/ArianaTower/ArianaTower_F1.qmd:1` |

---

## 4. 跨仓库契约、协议与离线主权核验矩阵

### 4.1 协议契约与离线可用性一致性核验

| 对等仓库 / 契约 | 协议 / 接口 | 审计核验状态 |
| :--- | :--- | :--- |
| `RFC 7946` (Web GIS Standard) | WGS84 lon/lat (`EPSG:4326`), no `crs` member | VIOLATION (`SEC-GM-01`: `174/176` files projected in `EPSG:32640` meters; only `2` `airport.geojson` are `CRS84`) |
| `MetaRang VOD Parcel Schema` | 10 properties (`id`, `owner`, `karbari`, `Region`, `stability`, `rgb`, `density`, `date`, `area`, `address`) | VERIFIED (`100%` across all `9,386` `MultiPolygon` features) |
| `map-api` & `map-web` | PMTiles/MBTiles (`z0..z20`) vector-tile compilation | QUEUED (`MR-GM-01-RFC7946-DEDUP` + `MR-GM-02-PMTILES-CI-GATE`) |
| `core-microservices` & `world-3d-client` | Ariana Island (`ar-`) multi-story tower floor polygons | VERIFIED (111 floors present; `qa31` & `to11` regions not yet committed) |
| `QGIS 3.26.0` (`.qmd` Sidecars) | 1:1 UTF-8 XML metadata pairing | PARTIAL (`SEC-GM-03`: `176/176` paired, `1` non-UTF-8 XML error in `TowerOne_F0.qmd`, `175` empty `<wkt>`) |

### 4.2 标准集成与协议调用示例

```bash
# Reproject a projected EPSG:32640 (UTM 40N) layer to RFC 7946 WGS84 for MapLibre/Leaflet/Tippecanoe:
ogr2ogr -f GeoJSON -t_srs EPSG:4326 -lco RFC7946=YES   ArianaTower_F1.wgs84.geojson   Earh/AryanaIsland/ArianaTower/ArianaTower_F1.geojson

# Inspect the 10 standardized parcel attributes present on all 9,386 MultiPolygon features:
jq '.features[0].properties' Earh/AryanaIsland/ArianaTower/ArianaTower_F1.geojson
# -> {"area":"8779","date":"7/18/2024","address":"ایران, جزیره آریایی","owner":"rgb","Region":"1","stability":"0","rgb":"i","id":"Ariana Island_F1_U1","density":"1","karbari":"t"}
```

---

## 5. 精确安装、构建与本地验证命令

```bash
# 1. Verify all 176 GeoJSON files parse cleanly as valid JSON
python3 -c "import json,pathlib; fs=sorted(pathlib.Path('.').rglob('*.geojson')); [json.loads(p.read_text(encoding='utf-8')) for p in fs]; print(f'OK: {len(fs)} GeoJSON files parsed')"

# 2. Verify 1:1 pairing between .geojson and .qmd files
echo "GeoJSON: $(find . -name '*.geojson' | wc -l) | QMD: $(find . -name '*.qmd' | wc -l)"

# 3. Audit CRS distribution & detect SHA-256 duplicates
python3 -c "import json,pathlib,collections; c=collections.Counter((json.loads(p.read_text()).get('crs') or {}).get('properties',{}).get('name','RFC7946') for p in pathlib.Path('.').rglob('*.geojson')); print(dict(c))"
```

---

## 6. 运行环境、构建目标与离线主权配置矩阵

| 配置键 / 构建目标 | 作用域 / 平面 | 运维职责与安全边界 |
| :--- | :--- | :--- |
| `Earh/AryanaIsland/` | Canonical Dataset Root | 228 files (`114` `.geojson` + `114` `.qmd`, `7,527` features); `Earh/` typo tracked in `SEC-GM-02`. |
| `EPSG:32640` vs `CRS84` | Spatial Reference System | 174 files in UTM Zone 40N meters (`[217853..221823, 2791948..2795638]`), 2 airport files in WGS84 (`[54.2280..54.2405, 25.2105..25.2179]`). |
| `karbari` / `rgb` Codes | Land-Use & VOD Classification | `karbari`: `t` (9,368), `n` (14), `g` (2), `s` (2); `rgb`: `h` (5,668), `k` (1,892), `i` (1,808), `nr` (14), `gl` (2), `fx` (2). |
| `*.qmd` Sidecars | QGIS 3.26.0 Metadata | 176 XML files; `TowerOne_F0.qmd` contains invalid byte `0xb0`, and 175 lack `<wkt>` CRS definitions (`SEC-GM-03`). |
| `Region Codes` | Taxonomy Naming Standard | `ar-` Ariana Island (committed); `qa31` Qazvin District 3 & `to11` Greater Tunb Island (planned). |

---

## 7. 零豁免四重门禁 `ci-actions@v2` 与活跃审计发现清单

### 7.1 四项强制零豁免 CI/CD 硬门禁 (`Zero-Override`)

| 硬门禁 | 可复用工作流 (`ci-actions@v2`) | 确定性强制校验范围 |
| :--- | :--- | :--- |
| 门禁 1：`governance` | `reusable-pr-governance.yml@v2` | 校验 Conventional Commit PR 标题、`Signed-off-by` DCO 提交签名、`Citizen-ID` (`HM-\d{4,10}`)、`Task-UID` 及 `Closes WORLD-OF-METARANG/<repo>#<num>` 绑定。 |
| 门禁 2：`auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` 与 `reusable-domain-pr-gates.yml@v2` | 执行技术栈检测、JSON/GeoJSON/YAML 校验、Vite/Node 构建检查及空间 GIS 领域门禁，严格强制 LF 换行符。 |
| 门禁 3：`security-gate` | `reusable-security-gate.yml@v2` | 在零豁免策略下执行 Gitleaks 机密扫描、Semgrep SAST、Trivy CVE 依赖扫描、40 位 Action SHA 锁定及 AI 红队审查。 |
| 门禁 4：`ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | 逐行审计 PR Diff 与关联 `task-hub` 强制规范及双语交付文档 `docs/tasks/<TASK-UID>/README.md` 的一致性。 |

### 7.2 活跃安全、离线主权与架构审计观察清单 (`AUDIT-v2026.12.19-R3`)

| 发现编号 | 严重级别 | 文件:行号与提交溯源 | 经核验的取证详情 |
| :--- | :---: | :--- | :--- |
| `SEC-GM-01` | **HIGH** | `Earh/AryanaIsland/*/*.geojson` (`174/176` files; `8875a1b` / `marzieh`) | RFC 7946 CRS violation: `174` of `176` GeoJSON datasets use projected `EPSG:32640` UTM 40N meters instead of WGS84 `EPSG:4326`, breaking direct MapLibre/Leaflet/Tippecanoe ingestion. |
| `SEC-GM-02` | **HIGH** | `Earh/AryanaIsland/` vs root `{airport,aryana-tower,...}/` (`299a22b` / `theAwmin`) | Canonical directory typo (`Earh/` instead of `Earth/`) plus `124` byte-identical SHA-256 duplicate files (`1,859` duplicated parcels, `34.8%` bloat), while `OneTower` (`52` floors) exists only inside `Earh/`. |
| `SEC-GM-03` | **MEDIUM** | `Earh/AryanaIsland/OneTower/TowerOne_F0.qmd:23`; `175/176 *.qmd` (`8875a1b` / `marzieh`) | Malformed non-UTF-8 XML in `TowerOne_F0.qmd` (Latin-1 byte `0xb0` at line 23 col 1273) and empty `<wkt>` CRS tags across `175` of `176` QGIS metadata sidecars. |
| `SEC-GM-04` | **MEDIUM** | `.github/workflows/metarang-core.yml:32-46; README.md` (`45114ab` / `c3e240e`) | Zero automated RFC 7946/QMD validation scripts or Tippecanoe `.pmtiles` build pipeline, legacy `iranpsc/Metaverse-Rang-Geographical-Maps` references, and `ai-spec-gate.needs` missing `security-gate`. |

---

## 8. `task-hub` Issue-First 工作流、XP 归属与五大治理金库

**梅塔朗元宇宙世界 (MetaRang)** 40 仓库生态中的每一项工程、GIS 数据集或文档变更均受 `WORLD-OF-METARANG/task-hub` 单一入口严格治理。严禁直接推送 `main`。贡献者在推送分支前必须通过 GitHub 原生 Sub-Issues API 绑定目标仓库子 Issue，使用 DCO (`git commit -s`) 签署每次提交，在双语 `docs/tasks/<TASK-UID>/README.md` 记录交付成果，并按四段式 XP 账本模板提交 PR。合并后，`task-hub` 自动核算可信工程 XP、更新国际开源履历，并向对应 Bale 工作群广播带签名的 11 字段回执。

**同步归档的五大治理金库 (`AUDIT-v2026.12.19-R3`)：**
- **Vault 1 (`audit-engine`):** `catalog/3d-spatial-unity/geo-maps/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/geo-maps.symbols.json` (`16` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/geo-maps.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/3d-spatial-unity/geo-maps-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/geo-maps.md` (`Schema.org/SoftwareSourceCode`)

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## 实时治理、跨仓库拓扑与主表（Master Sheet）图谱

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **规范角色与架构层:** `geo-maps` · `gis` / `3d-spatial-unity` (`ci_profile: gis-geojson`) — WGS84 (EPSG:4326) GeoJSON land parcels & offline vector map datasets | داده‌های مکانی WGS84 GeoJSON پلاک‌ها و نقشه‌های برداری آفلاین متارنگ
- **GOV-STAGE-11 交付路径:** 标准受控 `PR -> main` 流程 (`dokploy_stage_enabled: false`)
- **治理控制平面仓库:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [动态治理宪章 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上游提供方:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **下游消费方（`LOCKSTEP` 协同节点）:** 无（独立节点或控制平面）
- **已编目核心算法（`GOV-ALGO-10`）:** [`ALG-GIS-03`](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/Earh/AryanaIsland/Airport/airport.geojson#L2-L4) (FeatureCollection) · [中央注册表](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **10 标签页主 Google Sheet 实时公开链接（Commenter 权限）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
