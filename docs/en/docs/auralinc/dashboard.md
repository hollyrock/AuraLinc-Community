# Using the dashboard

This page explains the basics of the AuraLinc dashboard.
It works in the browser on PCs, tablets, and smartphones.

::: tip
The dashboard is currently available in Japanese only. Japanese screen labels are shown in parentheses.
:::

## Login

1. Open the dashboard URL provided by the operator in your browser
2. Enter your **user name (ユーザー名)** and **password (パスワード)**, then press **Log in (ログイン)**

Accounts are issued by the operator (you cannot sign up from the dashboard).
After your first login, change your password from the [profile](#profile) page.

## Screen layout

Switch pages from the menu on the left (on smartphones, the bar at the bottom of the screen).

| Menu | Contents | Shown in mode |
| --- | --- | --- |
| Home (ホーム) | Overview with charts, area map, weather | Explore / Plant growth |
| Growing plans (栽培プラン) | Placing plants on ridges | Plant growth |
| Reports (レポート) | Harvest reports | Plant growth |
| Sensors (センサー) | Environment charts, soil condition | Plant growth |
| My plants (マイ植物) | Registering the plants you grow | Plant growth |
| Areas (エリア) | Managing areas and devices | Explore / Plant growth |
| Settings (設定) | Display mode, auto refresh, and more | Explore / Plant growth |
| Help (ヘルプ) | How-to and link to the manual | Explore / Plant growth |
| Profile (プロフィール) | Name, contact details, password | Explore / Plant growth |

## Display modes

AuraLinc has two display modes for different purposes.
You can switch at any time in **Settings (設定) → Basic settings (基本設定) → Display mode (表示モード)**.

| Mode | Recommended for | Features |
| --- | --- | --- |
| Explore (探索) | Schools, workshops, environmental observation | Observe environmental data with charts and the area map; simple menu |
| Plant growth (植物育成) | Farming, gardening | Per-plant growing conditions, work notes, harvest reports, and more |

School accounts default to Explore; other accounts default to Plant growth.

## Home

### Home in Explore mode

| Section | Contents |
| --- | --- |
| Chart (top) | Sensor readings as time-series graphs |
| Area map (bottom left) | Sensor values as a heatmap on the area map. Switch between relative / absolute (相対 / 絶対) and area average / selected sensor (エリア平均 / 選択中のセンサー) |
| Weather map / satellite (bottom right) | Weather maps and satellite images from the Japan Meteorological Agency (source: JMA website) |

### Home in Plant growth mode

- Tabs for each area show indicator cards such as temperature and humidity.
- An icon for each plant you grow shows its environmental condition based on VPD (飽差).
- The "plant growth energy (植物の成長エネルギー)" card compares today's solar radiation with a sunny summer day (15.0 MJ/m²) and shows "needs a bit more sunlight / just right / strong sunlight (もう少し日光が必要 / ちょうどよい / 日差しが強め)".
- Record daily tasks with the **Watering (水やり)** button or the **Work notes (作業ノート)**.

## Registering areas and devices

Sensors are managed by area (field, greenhouse, classroom, etc.).

### Create an area

1. Open **Areas (エリア)** and press **New area (新しいエリア)**
2. Fill in the following and press **Save (保存)**

| Field | Contents |
| --- | --- |
| Area name (エリア名) | For example: Greenhouse 1, Science room |
| Soil type (土壌の種類) | The type of soil in the field |
| Number of ridges / blocks (畝の数 / ブロックの数) | Sections for placing plants in growing plans |
| Map range (地図の範囲) | The range shown on the area map |

### Add a device

1. On the area screen, press **Add device (デバイスを追加)** (＋)
2. Enter a **name (名前)** and the **DevEUI** (16 alphanumeric characters), then save

The DevEUI is printed on the device label or in the documents that came with it.
Devices pre-assigned by the operator can also be picked from **Unassigned devices (未割当のデバイス)**.

### Bulk import

With **Import from file (ファイルから一括入力)** you can register multiple devices at once from a CSV file.

```text
名前,DevEUI
House East,0123456789ABCDEF
House West,0123456789ABCDF0
```

The header row must be `名前,DevEUI` (name, DevEUI) as shown.

### Device status

| Status | Meaning |
| --- | --- |
| Online (オンライン) | Data has arrived recently |
| Offline (オフライン) | No data for a while (dead batteries, out of radio range, etc.) |

To remove a device from an area, press **Remove device (デバイスを外す)**.

## My plants

Register the plants you grow by type (種類) and variety (品種) (Plant growth mode).

1. Open **My plants (マイ植物)** and add a plant
2. Pick an existing type from **Choose type (種類を選ぶ)**, or press **Add new type (新しい種類を追加)**
3. Create a new type with **Choose from master (マスターから選ぶ)** (types prepared by the operator) or **Register custom (カスタムで新規登録)**

When registering a custom type, you can set the following.

| Field | Contents |
| --- | --- |
| Sunlight / Drought (日当たり / 乾燥) | Sunlight preference, drought tolerance |
| Planting / Harvest season (植え付け時期 / 収穫時期) | Specified by month |
| Common diseases (なりやすい病気) | Used to assess disease risk |
| Family (科) | Used for color coding (Solanaceae, Brassicaceae, etc.) |
| VPD max / min (飽差 上限 / 下限) | Suitable VPD range (kPa) |
| Required solar radiation (必要日射量) | Solar radiation needed per day (MJ/m²) |
| Icon | Plant icon (see [Create plant icons](./plant-icons)) |

## Growing plans

Place the plants registered in My plants onto the ridges of an area.
Placed plants are used for the indicators on Home and the disease risk display (low / medium / high).

## Work notes

Record daily tasks from **Work notes (作業ノート)** on Home.

Tasks you can record: watering, ventilation, weeding, plant care, soil care, sowing, transplanting, fertilizer / pesticide, harvest, end of crop, sensor installation, other (memo / anomaly record)

## Reports

Create harvest reports from the harvests recorded in the work notes.
Use **Print / Export (印刷 / 出力)** to print or save, and **Archive (保管)** to move a report to the archive.

## Sensors

| Tab | Contents |
| --- | --- |
| Environment charts (環境チャート) | Graphs of temperature, humidity, light, and more |
| Soil condition (土の状態) | Soil moisture, temperature, and EC from the soil sensor (when the soil sensor is enabled) |

## Measurements and units

| Measurement | Unit | Notes |
| --- | --- | --- |
| Temperature | °C | |
| Humidity | % | |
| Pressure | hPa | |
| Light | lx | |
| Solar radiation | W/m² | Cumulative solar radiation in MJ/m² |
| Dew point | °C | |
| VPD (vapor pressure deficit) | kPa | Shown as "dryness (乾燥度)" on area cards |
| Effective accumulated temperature | °C·day | |
| Leaf wetness duration | hours | |
| Soil moisture | % | Soil sensor |
| Soil temperature | °C | Soil sensor |
| EC (soil nutrients) | mS/cm | Soil sensor |
| Battery | V | |
| Signal (RSSI / SNR) | — | |

Battery status: **Good (良好)** (above 2.5 V), **Caution (注意)** (2.0–2.5 V), **Low (低下)** (below 2.0 V)

## Settings

### Basic settings (基本設定)

| Setting | Contents |
| --- | --- |
| Display mode (表示モード) | Switch between Explore and Plant growth |
| Home temperature / humidity sensor | Sensor shown on Home (default: automatic, area average) |
| Default area (標準のエリア) | The area shown first on Home |
| Auto refresh (データの自動更新) | Every 30 s / 1 min / 2 min / 5 min / off |
| Email notifications (メール通知) | Coming soon |
| Larger text (文字を大きく) | Coming soon |

### Advanced settings (アドバンス設定)

| Setting | Contents |
| --- | --- |
| Soil sensor (土壌センサー) | When on, soil moisture, temperature, and EC are shown |

## Profile

Register your name, address, postal code, phone number, and profile image.
You can also **change your password (パスワード変更)** here and check your subscription end date.

## Need help?

Check the [FAQ](./faq). If that does not solve it, contact your sales representative or ask in the [Community plaza](/en/community/).
