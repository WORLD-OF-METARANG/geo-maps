<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:34:06Z | f70752435611 -->
<div dir="ltr" lang="tr-TR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / geo-maps" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/geo-maps" />
  <meta itemprop="programmingLanguage" content="GeoJSON (176 files, 6.21 MB, 9,386 MultiPolygon features), QGIS 3.26.0 QMD XML Metadata (176 files)" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="tr-TR" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Resmi Diller (7/7):** [English](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/docs/i18n/README.ja.md)
> **Governance Role (`3d-spatial-unity` · `REPO-027`):** **MetaRang Evreni (WORLD-OF-METARANG)** için resmi %100 çevrimdışı egemen açık kaynak coğrafi poligon arşivi (`356` izlenen dosya: toplam `6.21 MB` ve `9,386` `MultiPolygon` parsel geometrisi içeren `176` `.geojson` dosyası ile birebir eşleşen `176` QGIS `3.26.0` `.qmd` XML üstveri dosyası). **Ariana Adası** (`ar-`) arazi kullanım bölgelerini (`Airport`, `Park`, `Tejari`) ve 4 adet 3B kulenin `111` ayrı katını (`ArianaTower F1..F40`, `OneTower F0..F51`, `ZeroTower F1..F12`, `MiddleTower F1..F7`) standart 10 alanlı parsel şemasıyla kapsar. Adli denetim iki YÜKSEK engel saptadı: `174/176` dosya RFC 7946 WGS84 standardını ihlal ederek `EPSG:32640` (UTM 40N metre) projeksiyonundadır ve kökteki `124` dosya `Earh/AryanaIsland/` ile birebir SHA-256 kopyasıdır.
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / geo-maps` (Çevrimdışı Egemen Coğrafi Poligonlar ve 3B Kule Kat Planları GeoJSON Arşivi)

**MetaRang Evreni (WORLD-OF-METARANG)** için resmi %100 çevrimdışı egemen açık kaynak coğrafi poligon arşivi (`356` izlenen dosya: toplam `6.21 MB` ve `9,386` `MultiPolygon` parsel geometrisi içeren `176` `.geojson` dosyası ile birebir eşleşen `176` QGIS `3.26.0` `.qmd` XML üstveri dosyası). **Ariana Adası** (`ar-`) arazi kullanım bölgelerini (`Airport`, `Park`, `Tejari`) ve 4 adet 3B kulenin `111` ayrı katını (`ArianaTower F1..F40`, `OneTower F0..F51`, `ZeroTower F1..F12`, `MiddleTower F1..F7`) standart 10 alanlı parsel şemasıyla kapsar. Adli denetim iki YÜKSEK engel saptadı: `174/176` dosya RFC 7946 WGS84 standardını ihlal ederek `EPSG:32640` (UTM 40N metre) projeksiyonundadır ve kökteki `124` dosya `Earh/AryanaIsland/` ile birebir SHA-256 kopyasıdır.

> **Güvenlik ve Açık Depo Bildirimi:** Üretim kimlik bilgilerini, veritabanı parolalarını, imzalama anahtarlarını, `.env` sırlarını veya şifrelenmemiş belirteçleri asla herkese açık dallara, Issue'lara veya Pull Request'lere göndermeyin. Güvenlik açıklarını `SECURITY.md` uyarınca gizli olarak bildirin.

---

## 1. Mimari Rol ve 4 Boyutlu Yönetişim Taksonomisi (4D Taxonomy)

**MetaRang Evreni (WORLD-OF-METARANG)** için resmi %100 çevrimdışı egemen açık kaynak coğrafi poligon arşivi (`356` izlenen dosya: toplam `6.21 MB` ve `9,386` `MultiPolygon` parsel geometrisi içeren `176` `.geojson` dosyası ile birebir eşleşen `176` QGIS `3.26.0` `.qmd` XML üstveri dosyası). **Ariana Adası** (`ar-`) arazi kullanım bölgelerini (`Airport`, `Park`, `Tejari`) ve 4 adet 3B kulenin `111` ayrı katını (`ArianaTower F1..F40`, `OneTower F0..F51`, `ZeroTower F1..F12`, `MiddleTower F1..F7`) standart 10 alanlı parsel şemasıyla kapsar. Adli denetim iki YÜKSEK engel saptadı: `174/176` dosya RFC 7946 WGS84 standardını ihlal ederek `EPSG:32640` (UTM 40N metre) projeksiyonundadır ve kökteki `124` dosya `Earh/AryanaIsland/` ile birebir SHA-256 kopyasıdır.

| Yönetişim Boyutu | Kaynak Koddan Doğrulanmış Değer | Resmi Referans |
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

## 2. Depolar Arası Mimari ve Çevrimdışı Egemenlik CBS Topolojisi

### 2.1 Depolar Arası Bağımlılık ve Etki Yarıçapı Akış Şeması

```mermaid
flowchart LR
    QGIS["GIS Authoring (QGIS 3.26.0 / DXF Import)"] -->|".geojson + .qmd (10 Parcel Fields)"| GEO["geo-maps (356 files · 6.21 MB)"]
    GEO -->|"Canonical Tree (228 files · 7,527 features)"| EARH["Earh/AryanaIsland/{Airport,Park,Tejari,4 Towers}"]
    GEO -->|"Duplicate Root Tree (124 files · SEC-GM-02)"| LEG["{airport,aryana-tower,middle-tower,park,tejari,zero-tower}/"]
    EARH -->|"P0 Reproject EPSG:32640 -> EPSG:4326 (MR-GM-01)"| TIP["Tippecanoe / ogr2ogr -> PMTiles z0..z20 & PostGIS"]
    TIP -->|"Offline Vector Tiles"| API["map-api -> map-web / app-reactjs / web-nextjs"]
    EARH -->|"Parcel & Tower Floor Polygons"| CORE["core-microservices (features-service) & world-3d-client"]
```

### 2.2 Uzamsal Çalışma Zamanı, Vektör Karo ve Çevrimdışı Dayanıklılık Sırası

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

## 3. Kod Tabanı Anatomisi ve Tam Dışa Aktarılan Semboller Matrisi (AST)

### 3.1 Doğrulanmış Depo Dizin Yapısı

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

### 3.2 İndekslenen Semboller, HTTP Uç Noktaları ve Coğrafi Veri Setleri

Full `16`-entry snapshot is archived in `WORLD-OF-METARANG/code-graph/snapshots/repos/geo-maps.symbols.json`:

| Sembol / Rota / Veri Seti | Tür | Kaynak Dosya ve Satır |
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

## 4. Sözleşmeler, Protokoller ve Depolar Arası Bağlantı Doğrulaması

### 4.1 Sözleşme Uyumluluğu ve Çevrimdışı Egemenlik Matrisi

| Eş Depo / Sözleşme | Protokol / Arayüz | Denetim Doğrulama Durumu |
| :--- | :--- | :--- |
| `RFC 7946` (Web GIS Standard) | WGS84 lon/lat (`EPSG:4326`), no `crs` member | VIOLATION (`SEC-GM-01`: `174/176` files projected in `EPSG:32640` meters; only `2` `airport.geojson` are `CRS84`) |
| `MetaRang VOD Parcel Schema` | 10 properties (`id`, `owner`, `karbari`, `Region`, `stability`, `rgb`, `density`, `date`, `area`, `address`) | VERIFIED (`100%` across all `9,386` `MultiPolygon` features) |
| `map-api` & `map-web` | PMTiles/MBTiles (`z0..z20`) vector-tile compilation | QUEUED (`MR-GM-01-RFC7946-DEDUP` + `MR-GM-02-PMTILES-CI-GATE`) |
| `core-microservices` & `world-3d-client` | Ariana Island (`ar-`) multi-story tower floor polygons | VERIFIED (111 floors present; `qa31` & `to11` regions not yet committed) |
| `QGIS 3.26.0` (`.qmd` Sidecars) | 1:1 UTF-8 XML metadata pairing | PARTIAL (`SEC-GM-03`: `176/176` paired, `1` non-UTF-8 XML error in `TowerOne_F0.qmd`, `175` empty `<wkt>`) |

### 4.2 Standart Entegrasyon ve Protokol Kullanım Örneği

```bash
# Reproject a projected EPSG:32640 (UTM 40N) layer to RFC 7946 WGS84 for MapLibre/Leaflet/Tippecanoe:
ogr2ogr -f GeoJSON -t_srs EPSG:4326 -lco RFC7946=YES   ArianaTower_F1.wgs84.geojson   Earh/AryanaIsland/ArianaTower/ArianaTower_F1.geojson

# Inspect the 10 standardized parcel attributes present on all 9,386 MultiPolygon features:
jq '.features[0].properties' Earh/AryanaIsland/ArianaTower/ArianaTower_F1.geojson
# -> {"area":"8779","date":"7/18/2024","address":"ایران, جزیره آریایی","owner":"rgb","Region":"1","stability":"0","rgb":"i","id":"Ariana Island_F1_U1","density":"1","karbari":"t"}
```

---

## 5. Kesin Kurulum, Derleme ve Yerel Doğrulama Komutları

```bash
# 1. Verify all 176 GeoJSON files parse cleanly as valid JSON
python3 -c "import json,pathlib; fs=sorted(pathlib.Path('.').rglob('*.geojson')); [json.loads(p.read_text(encoding='utf-8')) for p in fs]; print(f'OK: {len(fs)} GeoJSON files parsed')"

# 2. Verify 1:1 pairing between .geojson and .qmd files
echo "GeoJSON: $(find . -name '*.geojson' | wc -l) | QMD: $(find . -name '*.qmd' | wc -l)"

# 3. Audit CRS distribution & detect SHA-256 duplicates
python3 -c "import json,pathlib,collections; c=collections.Counter((json.loads(p.read_text()).get('crs') or {}).get('properties',{}).get('name','RFC7946') for p in pathlib.Path('.').rglob('*.geojson')); print(dict(c))"
```

---

## 6. Ortam, Derleme Hedefleri ve Çevrimdışı Egemenlik Yapılandırma Matrisi

| Yapılandırma Anahtarı / Hedef | Kapsam / Düzlem | Operasyonel Rol ve Güvenlik Sınırı |
| :--- | :--- | :--- |
| `Earh/AryanaIsland/` | Canonical Dataset Root | 228 files (`114` `.geojson` + `114` `.qmd`, `7,527` features); `Earh/` typo tracked in `SEC-GM-02`. |
| `EPSG:32640` vs `CRS84` | Spatial Reference System | 174 files in UTM Zone 40N meters (`[217853..221823, 2791948..2795638]`), 2 airport files in WGS84 (`[54.2280..54.2405, 25.2105..25.2179]`). |
| `karbari` / `rgb` Codes | Land-Use & VOD Classification | `karbari`: `t` (9,368), `n` (14), `g` (2), `s` (2); `rgb`: `h` (5,668), `k` (1,892), `i` (1,808), `nr` (14), `gl` (2), `fx` (2). |
| `*.qmd` Sidecars | QGIS 3.26.0 Metadata | 176 XML files; `TowerOne_F0.qmd` contains invalid byte `0xb0`, and 175 lack `<wkt>` CRS definitions (`SEC-GM-03`). |
| `Region Codes` | Taxonomy Naming Standard | `ar-` Ariana Island (committed); `qa31` Qazvin District 3 & `to11` Greater Tunb Island (planned). |

---

## 7. Sıfır Geçersiz Kılma 4 Kapılı `ci-actions@v2` Yönetişimi ve Aktif Denetim Bulguları

### 7.1 Dört Zorunlu Zero-Override CI/CD Sert Kapısı

| Sert Kapı | Yeniden Kullanılabilir İş Akışı (`ci-actions@v2`) | Deterministik Uygulama Kapsamı |
| :--- | :--- | :--- |
| Kapı 1: `governance` | `reusable-pr-governance.yml@v2` | Conventional Commit PR başlığını, `Signed-off-by` DCO imzasını, `Citizen-ID` (`HM-\d{4,10}`), `Task-UID` ve `Closes WORLD-OF-METARANG/<repo>#<num>` bağlantısını doğrular. |
| Kapı 2: `auto-ci` + `domain-pr-gates` | `reusable-auto-ci.yml@v2` ve `reusable-domain-pr-gates.yml@v2` | Yığın tespiti, JSON/GeoJSON/YAML doğrulaması, Vite/Node derleme kontrolleri ve sıkı LF satır sonlarıyla CBS alan kapılarını çalıştırır. |
| Kapı 3: `security-gate` | `reusable-security-gate.yml@v2` | Zero-Override politikası altında Gitleaks sır taraması, Semgrep SAST, Trivy CVE taraması, 40 karakterlik Action SHA sabitlemesi ve AI Red-Team incelemesi yürütür. |
| Kapı 4: `ai-spec-gate` | `reusable-ai-spec-gate.yml@v2` | PR farkını bağlı `task-hub` zorunlu teknik şartnamesine ve iki dilli `docs/tasks/<TASK-UID>/README.md` teslim belgesine göre satır satır denetler. |

### 7.2 Aktif Güvenlik, Çevrimdışı Egemenlik ve Mimari İzleme Listesi (`AUDIT-v2026.12.19-R3`)

| Bulgu Kimliği | Önem | Dosya:Satır ve Commit Kaynağı | Doğrulanmış Adli Kanıt |
| :--- | :---: | :--- | :--- |
| `SEC-GM-01` | **HIGH** | `Earh/AryanaIsland/*/*.geojson` (`174/176` files; `8875a1b` / `marzieh`) | RFC 7946 CRS violation: `174` of `176` GeoJSON datasets use projected `EPSG:32640` UTM 40N meters instead of WGS84 `EPSG:4326`, breaking direct MapLibre/Leaflet/Tippecanoe ingestion. |
| `SEC-GM-02` | **HIGH** | `Earh/AryanaIsland/` vs root `{airport,aryana-tower,...}/` (`299a22b` / `theAwmin`) | Canonical directory typo (`Earh/` instead of `Earth/`) plus `124` byte-identical SHA-256 duplicate files (`1,859` duplicated parcels, `34.8%` bloat), while `OneTower` (`52` floors) exists only inside `Earh/`. |
| `SEC-GM-03` | **MEDIUM** | `Earh/AryanaIsland/OneTower/TowerOne_F0.qmd:23`; `175/176 *.qmd` (`8875a1b` / `marzieh`) | Malformed non-UTF-8 XML in `TowerOne_F0.qmd` (Latin-1 byte `0xb0` at line 23 col 1273) and empty `<wkt>` CRS tags across `175` of `176` QGIS metadata sidecars. |
| `SEC-GM-04` | **MEDIUM** | `.github/workflows/metarang-core.yml:32-46; README.md` (`45114ab` / `c3e240e`) | Zero automated RFC 7946/QMD validation scripts or Tippecanoe `.pmtiles` build pipeline, legacy `iranpsc/Metaverse-Rang-Geographical-Maps` references, and `ai-spec-gate.needs` missing `security-gate`. |

---

## 8. `task-hub` Issue-First İş Akışı, XP Atıfı ve 5 Yönetişim Kasası

40 depolu **MetaRang Evreni (WORLD-OF-METARANG)** ekosistemindeki her mühendislik, CBS verisi veya belge değişikliği `WORLD-OF-METARANG/task-hub` tarafından yönetilen tek girişli yaşam döngüsünü izler. `main` dalına doğrudan push yasaktır. Katılımcılar herhangi bir dalı göndermeden önce yerel GitHub Sub-Issues API ile alt Issue bağlar, her commit'i DCO (`git commit -s`) ile imzalar, iki dilli `docs/tasks/<TASK-UID>/README.md` dosyasını yazar ve 4 bölümlü XP Defteri şablonuyla PR açar. Birleştirme sonrası `task-hub` doğrulanmış XP hesaplar, uluslararası açık kaynak özgeçmişini günceller ve deponun Bale çalışma grubuna 11 alanlı imzalı makbuz yayınlar.

**Senkronize 5 Yönetişim Kasası Arşivi (`AUDIT-v2026.12.19-R3`):**
- **Vault 1 (`audit-engine`):** `catalog/3d-spatial-unity/geo-maps/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`v2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/geo-maps.symbols.json` (`16` entries)
- **Vault 3 (`repo-topology`):** `topology/agents-guides/geo-maps.GEMINI.md` (mirrored to root `GEMINI.md`)
- **Vault 4 (`executive-specs`):** `architecture/dossiers/3d-spatial-unity/geo-maps-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/geo-maps.md` (`Schema.org/SoftwareSourceCode`)

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## Canlı Yönetişim, Çapraz Depo Topolojisi ve Master Sheet Grafiği

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **Resmî Rol ve Mimari Katman:** `geo-maps` · `gis` / `3d-spatial-unity` (`ci_profile: gis-geojson`) — WGS84 (EPSG:4326) GeoJSON land parcels & offline vector map datasets | داده‌های مکانی WGS84 GeoJSON پلاک‌ها و نقشه‌های برداری آفلاین متارنگ
- **GOV-STAGE-11 Teslimat Hattı:** Standart yönetişim kapılı `PR -> main` (`dokploy_stage_enabled: false`)
- **Yönetişim Kontrol Düzlemi Depoları:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Yaşayan Anayasa `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Üst Akış Sağlayıcılar:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Alt Akış Tüketiciler (`LOCKSTEP` Eşleri):** Yok (bağımsız düğüm)
- **Kataloglanmış Çekirdek Algoritmalar (`GOV-ALGO-10`):** [`ALG-GIS-03`](https://github.com/WORLD-OF-METARANG/geo-maps/blob/main/Earh/AryanaIsland/Airport/airport.geojson#L2-L4) (FeatureCollection) · [Merkezî Kayıt Defteri](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Canlı 10 Sekmeli Master Google Sheet (Herkese Açık Yorumcu Bağlantıları):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
