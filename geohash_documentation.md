# Technical Documentation: Geohash Spatial Indexing Algorithm & System Architecture

**Project:** LogiRoute Spatial Indexing Engine (`org.bytebloom.logiroute`)

**Case Study:** Hierarchical Spatial Tracing from Palestine to Al-Aqsa University (Gaza Campus)

**Target Reference Coordinates:** $31.5108^\circ\text{ N}, 34.4401^\circ\text{ E}$

**Visual Reference Source:** [geohash.es](https://geohash.es)


## 1. Technical Introduction

### 1.1 Overview

Geohash encodes two-dimensional geographic coordinates (latitude and longitude) into a one-dimensional string representation.

### 1.2 Recursive Binary Subdivision

The core mechanism of the Geohash algorithm relies on recursively bisecting the global coordinate space:

* **Longitude ($\lambda$):** Initialized within the interval $[-180^\circ, +180^\circ]$.

* **Latitude ($\phi$):** Initialized within the interval $[-90^\circ, +90^\circ]$.

During each iteration, the target coordinate is evaluated against the midpoint of the current interval:

* If the coordinate falls in the upper (right/north) half, it is assigned a binary bit of `1`, and the upper half becomes the new active interval.

* If the coordinate falls in the lower (left/south) half, it is assigned a binary bit of `0`, and the lower half becomes the new active interval.

### 1.3 Bit Interleaving & Base32 Encoding

Once binary sequences are generated independently for both longitude and latitude, they are merged via **bit interleaving** to preserve two-dimensional spatial balance:

* **Even-indexed bits ($0, 2, 4, \dots$):** Represent **Longitude ($\lambda$)**.

* **Odd-indexed bits ($1, 3, 5, \dots$):** Represent **Latitude ($\phi$)**.

The interleaved binary stream is then grouped into 5-bit chunks (representing decimal integers from $0$ to $31$). Each 5-bit value is mapped to a specific ASCII character using the standard Geohash **Base32 alphabet**:

```
0123456789bcdefghjkmnpqrstuvwxyz
```

> **Design Note:** The characters `a`, `i`, `l`, and `o` are intentionally omitted from the Geohash Base32 character set to minimize visual ambiguity with numeric digits (`1` and `0`) during manual transcription.

### 1.4 Spatial Locality & Edge-Case Resolution

Geohash projects two-dimensional spatial coordinates onto a one-dimensional **Z-order curve** (Morton code). Consequently, geographic points in close proximity generally share a common string prefix, allowing database engines to execute rapid range queries.

However, due to discontinuities inherent in Z-order space-filling curves, two geographically adjacent points separated by a major grid boundary may possess entirely different Geohash prefixes (known as **Edge Cases**). To guarantee complete spatial coverage during proximity queries, systems must compute the target cell's **8 surrounding neighbor cells** (N, NE, E, SE, S, SW, W, NW) alongside the primary cell.

## 2. Hierarchical Spatial Tracing: Palestine to Al-Aqsa University (Gaza Campus)

The following section details the progressive refinement of the Geohash bounding box across **7 precision levels** (matching the system's default indexing depth), narrowing down from the broader Eastern Mediterranean region to the exact campus boundaries of Al-Aqsa University in Gaza City, Palestine (`sv87r8q`).

> **Note on Visual Figures:** All spatial grid visualizations and bounding box previews referenced in Figures 1 through 7 are generated and captured via [**geohash.es**](https://geohash.es).

### Step 1: Macro-Regional Level (Precision Level 1)

* **Full Geohash String:** `s`

* **Added Character:** `s`

* **5-Bit Binary Representation:** `11000`

**8 Surrounding Neighbors:**

| Northwest (NW) | North (N) | Northeast (NE) | 
| ----- | ----- | ----- | 
| `g` | `u` | `v` | 
| **West (W)** | **Target Cell** | **East (E)** | 
| `e` | **`s`** | `t` | 
| **Southwest (SW)** | **South (S)** | **Southeast (SE)** | 
| `7` | `k` | `m` | 

>![Figure1](src/resources/geohash/level_1.png)
>
> **Figure 1:** Spatial Bounding Box for Geohash Level 1 (`s`) — *Source: geohash.es*

### Step 2: Sub-Regional Level (Precision Level 2)

* **Full Geohash String:** `sv`

* **Added Character:** `v`

* **5-Bit Binary Representation:** `11011`

**8 Surrounding Neighbors:**

| Northwest (NW)     | North (N)       | Northeast (NE)     | 
|--------------------|-----------------|--------------------| 
| `sw`               | `sy`            | `tn`               | 
| **West (W)**       | **Target Cell** | **East (E)**       | 
| `st`               | **`sv`**        | `tj`               | 
| **Southwest (SW)** | **South (S)**   | **Southeast (SE)** | 
| `ss`               | `su`            | `th`               | 

> ![Figure2](src/resources/geohash/level_2.png)
>
> **Figure 2:** Spatial Bounding Box for Geohash Level 2 (`sv`) — *Source: geohash.es*

### Step 3: National / Territory Level (Precision Level 3)

* **Full Geohash String:** `sv8`

* **Added Character:** `8`

* **5-Bit Binary Representation:** `01000`


**8 Surrounding Neighbors:**

| Northwest (NW)     | North (N) | Northeast (NE) | 
|--------------------| ----- | ----- | 
| `stz`              | `svb` | `svc` | 
| **West (W)**       | **Target Cell** | **East (E)** | 
| `stx`              | **`sv8`** | `sv9` | 
| **Southwest (SW)** | **South (S)** | **Southeast (SE)** | 
| `str`              | `sv2` | `sv3` | 

> ![Figure3](src/resources/geohash/level_3.png)
>
> **Figure 3:** Spatial Bounding Box for Geohash Level 3 (`sv8`) — *Source: geohash.es*

### Step 4: Gaza Strip Coastal Sector (Precision Level 4)

* **Full Geohash String:** `sv87`

* **Added Character:** `7`

* **5-Bit Binary Representation:** `00111`

**8 Surrounding Neighbors:**

| Northwest (NW) | North (N) | Northeast (NE) | 
| ----- | ----- | ----- | 
| `sv8h` | `sv8k` | `sv8s` | 
| **West (W)** | **Target Cell** | **East (E)** | 
| `sv85` | **`sv87`** | `sv8e` | 
| **Southwest (SW)** | **South (S)** | **Southeast (SE)** | 
| `sv84` | `sv86` | `sv8d` | 

> ![Figure4](src/resources/geohash/level_4.png)
>
> **Figure 4:** Spatial Bounding Box for Geohash Level 4 (`sv87`) — *Source: geohash.es*

### Step 5: Municipal / Gaza City Level (Precision Level 5)

* **Full Geohash String:** `sv87r`

* **Added Character:** `r`

* **5-Bit Binary Representation:** `10111`

**8 Surrounding Neighbors:**

| Northwest (NW) | North (N) | Northeast (NE) | 
| ----- | ----- | ----- | 
| `sv87w` | `sv87x` | `sv8k8` | 
| **West (W)** | **Target Cell** | **East (E)** | 
| `sv87q` | **`sv87r`** | `sv8e2` | 
| **Southwest (SW)** | **South (S)** | **Southeast (SE)** | 
| `sv87n` | `sv87p` | `sv8e0` | 

> ![Figure5](src/resources/geohash/level_5.png)
>
> **Figure 5:** Spatial Bounding Box for Geohash Level 5 (`sv87r`) — *Source: geohash.es*

### Step 6: District / Neighborhood Level (Precision Level 6)

* **Full Geohash String:** `sv87r8`

* **Added Character:** `8`

* **5-Bit Binary Representation:** `01000`

**8 Surrounding Neighbors:**

| Northwest (NW)     | North (N)       | Northeast (NE)     | 
|--------------------|-----------------|--------------------| 
| `sv87r3`           | `sv87r9`        | `sv87rc`           | 
| **West (W)**       | **Target Cell** | **East (E)**       | 
| `sv87r2`           | **`sv87r8`**    | `sv87rb`           | 
| **Southwest (SW)** | **South (S)**   | **Southeast (SE)** | 
| `sv87qr`           | `sv87px`        | `sv87pz`           | 

> ![Figure6](src/resources/geohash/level_6.png)
>
> **Figure 6:** Spatial Bounding Box for Geohash Level 6 (`sv87r8`) — *Source: geohash.es*

### Step 7: Campus / Building Level (Precision Level 7 — Active Index Resolution)

* **Full Geohash String:** `sv87r8q`

* **Added Character:** `q`

* **5-Bit Binary Representation:** `10110`

**8 Surrounding Neighbors:**

| Northwest (NW)     | North (N)       | Northeast (NE)     | 
|--------------------|-----------------|--------------------| 
| `sv87r8t`          | `sv87r8w`       | `sv87r8x`          | 
| **West (W)**       | **Target Cell** | **East (E)**       | 
| `sv87r8m`          | **`sv87r8q`**   | `sv87r8r`          | 
| **Southwest (SW)** | **South (S)**   | **Southeast (SE)** | 
| `sv87r8j`          | `sv87r8n`       | `sv87r8p`          | 

> ![Figure7](src/resources/geohash/level_7.png)
>
> **Figure 7:** Spatial Bounding Box for Geohash Level 7 (`sv87r8q`) — *Source: geohash.es*

## 3. Summary Matrix of Hierarchical Precision

The table below consolidates the seven primary Geohash precision levels (up to the system's active indexing precision of 7, with sub-meter refinement extending to level 12: `sv87r8qzp2t4` as verified via **geohash.es**):

| Precision Level | Geohash String | Added Character | 5-Bit Binary | Cell Dimensions (Width × Height) | Geographic Coverage | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **1** | `s` | `s` | `11000` | $\approx 5,000\text{ km} \times 5,000\text{ km}$ | Eastern Mediterranean & North Africa | 
| **2** | `sv` | `v` | `11011` | $\approx 1,250\text{ km} \times 625\text{ km}$ | Southern Levant & Sinai Peninsula | 
| **3** | `sv8` | `8` | `01000` | $\approx 156\text{ km} \times 156\text{ km}$ | Palestine (Coastal & Southern Regions) | 
| **4** | `sv87` | `7` | `00111` | $\approx 39.1\text{ km} \times 19.5\text{ km}$ | Gaza Strip Coastal Sector & Gaza Governorate | 
| **5** | `sv87r` | `r` | `10111` | $\approx 4.89\text{ km} \times 4.89\text{ km}$ | Gaza City (Western & Southwestern Perimeter) | 
| **6** | `sv87r8` | `8` | `01000` | $\approx 1.22\text{ km} \times 0.61\text{ km}$ | Tel al-Hawa District & Immediate Vicinity | 
| **7** | `sv87r8q` | `q` | `10110` | $\approx 153\text{ m} \times 153\text{ m}$ | **Al-Aqsa University (Gaza Campus)** | 

## 4. Architecture & Implementation (`LogiRoute`)

The spatial indexing module in **LogiRoute** is structured using **Clean Architecture**, separating low-level Geohash computations from business use cases:

* **Geohash Engine (`data.geohash`):** `GeohashImpl` implements the `Geohash` interface to encode coordinates into Base32 strings (`encode`), reconstruct cell boundaries (`decodeBounds`), and calculate the 8 surrounding cells (`neighbors`) while handling polar and dateline edge cases.
* **In-Memory Spatial Index (`WarehouseGeohashIndex`):** Maps 7-character Geohash prefixes ($\approx 153\text{ m} \times 153\text{ m}$) to `Warehouse` collections (`Map<String, List<Warehouse>>`) for $O(1)$ average proximity lookups across a 9-cell window (center + 8 neighbors).
* **Repository Layer (`SpatialWarehouseRepositoryImpl`):** Wraps `WarehouseRepository` using the Decorator pattern to lazily build the spatial index on first query and keep it synchronized during warehouse additions or deletions.
- **Domain Use Cases (`domain.usecase.warehouses`):** Exposes clean entry points for spatial operations:
    - `GetNearbyWarehousesUseCase` — retrieves nearby warehouses around a given `(lat, lon)` coordinate.
    - `GetSpatiallyIndexedWarehousesUseCase` — builds the full spatial index from stored warehouses.
    - `AddWarehouseToSpatialIndexUseCase` — inserts or updates a warehouse in the spatial index.
    - `RemoveWarehouseFromSpatialIndexUseCase` — removes a warehouse from the spatial index by ID.