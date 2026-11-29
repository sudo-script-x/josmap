# JosMap — J-Town Guide

> **An offline-first 3D city map, HD satellite navigator, and local companion built specifically for Greater Jos, Plateau State, Nigeria.**

![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B%20(arm64)-005146)
![Offline Ready](https://img.shields.io/badge/Offline-100%25%20Self--Contained-0f6b5d)
![Coverage](https://img.shields.io/badge/Region-Greater%20Jos%20%E2%80%A2%20Bukuru%20%E2%80%A2%20Shere%20Hills-48645d)
![Size](https://img.shields.io/badge/APK%20Size-~70%20MB-723625)

JosMap brings together street-level 3D mapping, pre-bundled HD satellite imagery, turn-by-turn routing, neighborhood safety context, and direct satellite GPS in a single self-contained app — designed to work reliably even when mobile data drops or your phone is in Airplane Mode.

---

## Why JosMap?

Most navigation apps break down or go blank the moment you lose cellular coverage, run out of data, or enter low-signal highland valleys around the Plateau. **JosMap ships with the entire city already inside the app**:

- **Zero data required to browse, search, or navigate** across Jos North, Jos South, Bukuru, Rayfield, Lamingo, Shere Hills, Vom, and Kuru.
- **No blank grid when offline** — both the vector street map and HD City Core satellite imagery work straight out of the installer.
- **Built for real local navigation** — from major expressways and market cores to neighborhood footpaths, hospitals, schools, and local landmarks.

---

## Inside the App

JosMap is organized around five focused tabs:

### 1. Discover
Your daily J-Town briefing screen:
- Live **ward, neighborhood, and elevation (meters above sea level)** readout for your current position.
- **Plateau weather card** with seasonal highland awareness (cool Harmattan, rainy season, or current forecast when connected).
- Quick access to saved spots, city highlights, and popular J-Town categories.

### 2. Map
A clean, minimalist 2D & 3D interactive map tailored to Jos's highland terrain:
- **Three Visual Themes:** **Daylight**, **Golden Sunset**, and **Midnight**.
- **True 3D Highland Terrain & Buildings:** Sculpted 3D building footprints across the city, Shere Hills mountain relief (1,700 m+), and custom 3D Jos landmarks and pine groves.
- **6-Stop 3D Flyover Tour:** A guided aerial preview over *Shere Hills Granite Peaks*, *Lamingo Dam & JUTH*, *Jos National Museum & MOTNA*, *Secretariat Junction Flyover*, *Jos Wildlife Park Pine Forest*, and *Rayfield Resort & Government House*.
- **Hybrid HD Satellite View:** Crisp satellite imagery layered cleanly underneath street labels, roads, and landmarks.
- **Instant Offline Search & Measure Tool:** Find streets, schools, clinics, markets, ATMs, and wards instantly offline, save favorites (`Home`, `Work`, `Favorite`), or tap points on the map to measure real-world distances.
- **Ward Boundaries & Quick Jump Presets:** Toggle 66 administrative ward boundaries or test routes from preset Jos hubs like *Terminus*, *Unijos Permanent Site*, *JUTH Lamingo*, *Rayfield*, *Bukuru Express*, *Vom*, and *Kuru*.

### 3. Trips
Explore the Plateau beyond daily commutes:
- **12 Curated Scenic Destinations & Excursions**, including *Shere Hills*, *Jos Wildlife Park*, *Jos National Museum & MOTNA*, *Rayfield Resort & Boating Lake*, *Rayfield Golf Club*, *Lamingo Dam Scenic Overlook*, *Jos Polo Field*, *Vom Highlands*, *Assop Falls (Riyom)*, *Riyom Rock Formation*, and *Kurra Falls*.
- **3 Multi-Stop Itineraries** (*J-Town Culture & Chill Day*, *Highland Peaks & Breezes*, and *South-West Waterfall Road Trip*) with interactive map pins.

### 4. Directory
A local Plateau companion highlighting what makes Jos distinct:
- **12 Featured Local Businesses & Hubs**, including agriculture and market landmarks like *Farin Gada Wholesale Produce Market*.
- **12 Highland Flora & Produce Guides**, covering *Jos Strawberries*, *Plateau Irish Potatoes*, *Acha (Fonio)*, *Jos Pine & Eucalyptus Groves*, *Jacaranda & Bougainvillea*, *Plateau Arabica Coffee*, and *Shere Hills Aloe*.

### 5. Safety
Practical, street-level awareness without sensationalism:
- **11 Localized Safety Advisory Zones** across Greater Jos (covering busy market corridors like *Terminus & Gangare* and *Farin Gada*, calmer hubs like *Rayfield* and *Jos GRA*, and outlying rural fringes around *Bassa* and *Barkin Ladi*), complete with daytime vs. night-time advice and practical street tips.
- **Automatic Route Safety Alerts:** Planning a trip shows whether your path passes through an elevated-vigilance or caution zone.
- **Quick Emergency Numbers:** Instant one-tap access to Nigeria emergency contacts (`112`, `FRSC 122`, and local Plateau response lines).

---

## Navigation & Guided Offline Satellite GPS

JosMap supports full **offline turn-by-turn navigation** alongside a smart **dual-mode GPS experience**:

### Turn-by-Turn Routing (100% Offline)
- **Three Travel Modes:** **Drive**, **Bike**, and **Walk**.
- **Step-by-Step Instructions & Voice Guidance:** Spoken and on-screen maneuver cards.
- **Route Elevation Profile:** Preview total climb, total descent, and terrain steepness before setting off.
- **Automatic Off-Route Recalculation:** If you take a different turn, JosMap recalculates a fresh route right on your phone without internet.

### Smart Online + Guided Offline Satellite GPS
- **When Online (Normal Mode):** Uses fast standard Android positioning for an almost instant location lock (typically 2–5 seconds).
- **When Offline (Zero Internet / Airplane Mode):** JosMap detects the lost connection and offers an optional **Offline Satellite GPS** mode right on the map:
  1. Explains clearly that the app supports direct satellite GPS without mobile data.
  2. Guides the user outdoors (*"Go outside and stay outside for 1 to 2 minutes with a clear view of the sky"*), since pure satellite cold locks without cell-tower assistance take longer than online A-GPS.
  3. Shows **real hardware progress** while connecting — satellites locked vs. satellites visible overhead, signal quality, and elapsed timer — plus compass-assisted heading once locked even when standing still.
  4. **Automatic Switch-Back:** As soon as a stable internet connection returns, JosMap automatically switches back to fast standard GPS and notifies you unobtrusively.

---

## Bundled HD Satellite & Partial Area Refresh

JosMap ships with pre-packaged **HD Core** satellite imagery built into the APK, using a **Base + Delta** storage design:

- **Pre-Bundled Out of the Box:** Low-to-mid zoom imagery (`z10–z15`) for all of Greater Jos plus high-resolution city core imagery (`z16`) across central Jos–Bukuru (`2,186` tiles total).
- **Partial Area Refresh ("Refresh This Area"):** Whenever you are back online in the future and want newer satellite imagery for a specific neighborhood, open **Map Style & Layers** and tap **Refresh This Area** — JosMap downloads only your currently visible area (~1–3 MB) as a clean update layer without redownloading the whole city, and lets you clear downloaded updates anytime.

---

## Map Coverage & Offline Dataset

| Metric | Coverage / Count |
| :--- | :--- |
| **Geographic Bounding Box** | `8.76°E – 9.05°E`, `9.68°N – 10.02°N` (Greater Jos – Bukuru – Shere Hills – Vom – Kuru) |
| **3D Building Footprints** | **322,826** buildings |
| **Roads, Streets & Paths** | **11,699** segments (`89,314` intersections / `187,247` routing edges) |
| **Deduplicated Places & POIs** | **3,304** searchable points (`911` schools, `897` worship centers, `412` hospitals/clinics, `147` hotels, `128` restaurants, `125` shops, `83` government offices, `80` fuel stations, `76` university sites, `67` pharmacies, `63` banks, `24` police stations & more) |
| **Neighborhoods, Villages & Wards** | **804** named settlements & places + **66** administrative wards |
| **Pre-Bundled HD Satellite** | **2,186** tiles (`z10–z15` Greater Jos + `z16` Core Jos–Bukuru) |
| **Elevation Model** | 30 m terrain relief covering valleys to **1,700 m+** Shere Hills peaks |

**Map & Imagery Sources:** Built from fused open geospatial datasets including **OpenStreetMap**, **Overture Maps**, **GRID3 Nigeria**, **GeoNames**, **SRTM / Terrarium 30 m DEM**, and **Esri World Imagery**.

---

## Installation (Android)

1. Download **`JosMap-v1.0-arm64.apk`** (~70 MB) from the Releases page (for Android 7.0+ 64-bit `arm64-v8a` phones).
2. Open the APK file on your phone. If prompted, enable **Allow from this source** for your browser or file manager.
3. If **Google Play Protect** displays a prompt for sideloaded apps, tap **More details → Install anyway**.
4. Open **JosMap** and grant **Precise Location** when asked so live navigation and offline satellite locking can operate.
5. *(Optional Offline Test)* Turn on **Airplane Mode** (keep phone **Location** ON), step outside with clear sky view, open the **Map** tab, and tap **Use Offline GPS**.

---

## Privacy & Permissions

- **100% On-Device Data:** Your saved places, search queries, and routes stay strictly on your device — **no accounts, no sign-ins, and no tracking analytics**.
- **Precise Location (`ACCESS_FINE_LOCATION`):** Used solely to show your blue dot on the map, speak turn-by-turn directions, and read direct hardware satellite status in Offline GPS mode.
- **Network State & Internet (`ACCESS_NETWORK_STATE`, `INTERNET`):** Used only to detect offline vs. stable online transitions, fetch optional live weather, and refresh a selected neighborhood's satellite tiles when you explicitly request it.
