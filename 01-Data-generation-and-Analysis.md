# The Repository
The data generation process was done in a separate project repository to avoid dependency problems.
The repositopry can be found here: [dataviz_backed](https://github.com/a-rabanus/dataviz_backend)

# References
* [DeepFashion2](https://github.com/switchablenorms/DeepFashion2)
* [Detectron2](https://github.com/facebookresearch/detectron2)
* [YOLOv8](https://yolov8.com/)
* [Nominatim API](https://nominatim.org/release-docs/develop/api/Overview/)
* [Mapillary API](https://www.mapillary.com/developer/api-documentation)
* [Data base schema](https://mermaid.live/edit#pako:eNqNVltvokAY_SuTedZGuwItb16oNbsW49JkuzEhAzPCZGGGjENSa_3vO1xFilqf4Lue78z5Rg7Q55hAExIxoygQKN4wAKYL5w18fvb7_ABerMX8eWK_rp9tewZMEKJdO2SxHM8t5fI5k4iy3H-ediVw-st2nhcvc3c6dqy5va6r1o7frxPnbWWdehdlyrAYJTSKkNi7mEjiS8rZ7hTa6a0arO3Vypq5FapEcJz65GbexJ69uavx2nEnE_tP1etSVnuahWMtT_hatS4EC7IlgjCfYNfbf4-0MtNHkgRc0A9yTnbF6eWGlBUpN1lUQmggzJmoBXLIngCgTAKfyr1LMVj9LGw7KSgLAEMxKQ0-Yoxg4HEeEcRAYfU8_g4keZfluy-IGgm7SIKZmt1ZLK3cc_wqukZzRmgQejwVIee4iaKJ7OmbyC4CaSOugJ0024BEYxSQW1A6sbdwbmlE3ATJsLBihUrSmKijT2QqcoQ1jq6DbGK6hAacdVSz8yRRlbPWp3Als4AyFLnVaNcBgYKkiCuNKhygYVNMpwyrVq7i0q3qgla95hEUrg071vI7W-6mDkvsnfzfYLeu3lrbRnmP472KF9LNdHC7fhZVGNQwUXYzbinOFqkpno59b04UcRlmZJXL3rVmksriqMqKXy6Crnq71JP75KtIu_q1xipTO2fI75iuflSS-Apj3fQ-fRfZpdFayH0ecdF5Ig2BIqmCvVQWV-QR9mAgKIbmFkU70oMxETHK3mE-5gbKkKjLBJrqESPxbwOVUlVSgthfzmNoSpGqNMHTIKxe0iQTevmnXEcQhomYqu2Q0NTyAtA8wHdo6sbdyNCGo9GjNlQ_Xe_BPTT794PhnfEw0IxHzdCNB-Ph2IMfecvh3VDThvpgoD-OdE3_Ydz3IMFUcrEsvgjyD4Pjf8emqFY)
* [UMAP: Uniform Manifold Approximation and Projection](https://umap-learn.readthedocs.io/en/latest/)](https://umap-learn.readthedocs.io/en/latest/)
* [NVIDIA TensorRT](https://developer.nvidia.com/tensorrt)](https://developer.nvidia.com/tensorrt)

# Backend Architecture

Pipeline executes via modular, decoupled stages. State transitions managed via SQLite3 database (`pipeline.db`) utilizing Write-Ahead Logging (WAL) and concurrent locks.

## 1. Geographic Seeding
**Target Script:** `populate_cities_table.py`
Filters target municipalities from `worldcities.csv` using strict parameters: German jurisdiction, population bound between 150,000 and 5,000,000. Queries Nominatim API to extract JSON bounding boxes for qualifying zones. Commits geographic data to the `cities` table.

## 2. Image Acquisition
**Target Script:** `download_pipeline.py`
Executes asynchronous HTTP requests to the Mapillary API utilizing `aiohttp`. Maximizes spatial density by querying Nominatim for specific Points of Interest (POIs) (e.g., Altstadt, Hauptbahnhof, Universität) to constrain bounding box targets. Subdivides primary bounding boxes into 0.02-degree coordinate grids. Downloads thumbnail binaries and writes spatiotemporal metadata to `images_detected`.

## 3. Pedestrian Detection
**Target Script:** `detection_pipeline.py`
Deploys YOLOv8 for human entity detection within source imagery. Enforces a strict 0.75 confidence threshold. Generates coordinate bounds and extracts cropped pixel arrays to local storage. Implements multithreaded I/O (`ThreadPoolExecutor`) to asynchronously write crops and purge invalid source files lacking target entities. Commits extraction paths to `person_detected`.

## 4. Clothing Segmentation & Extraction
**Target Script:** `clothing_analysis_pipeline.py`
Processes localized person crops via Detectron2. Integrates Mask R-CNN instance segmentation with Keypoint R-CNN pose estimation. Validates categorical classifications against anatomical keypoint restrictions to eliminate topological false positives (e.g., trousers mandate ankle visibility).
Extracts deterministic physical metrics:
* **Color:** Computes normalized HSV vectors mapped exclusively to segmented tensor regions.
* **Texture:** Calculates Laplacian variance across masked grayscale image matrices.
* **Area:** Quantifies pixel ratio of specific garments relative to total crop dimensions.
Writes quantitative output to `clothing_item_detected`.

Anatomical Categories (DeepFashion2 mapped):
1: Short Sleeve Top, 2: Long Sleeve Top, 3: Short Outwear, 4: Long Outwear, 5: Vest, 6: Sling, 7: Shorts, 8: Trousers, 9: Skirt, 10: Short Dress, 11: Long Dress, 12: Vest Dress, 13: Sling Dress.

## 5. Dimensionality Reduction
**Target Script:** `generate_feature_matrix.py`
Aggregates relational database records via Polars DataFrames. Computes cyclic temporal features (sine/cosine functions of month, day, hour) and Cartesian spatial coordinates derived from raw geolocations. Executes PyTorch Autoencoder training (Linear layers, BatchNorm1d, LeakyReLU) to project visual, spatial, and temporal high-dimensional variables into a 2D latent space (`x`, `y`).
Generates distinct environmental configurations (base, time, loc, time_loc) for isolated items and aggregated outfit composites.

*`item_{config}.csv` output schema:*
| Field | Type | Description |
|---|---|---|
| `id` | Integer | Unique item identifier (`id_item`) |
| `x` | Float | Autoencoder embedding geometry |
| `y` | Float | Autoencoder embedding geometry |
| `id_image` | BigInt | Mapillary source file identifier |
| `crop_path` | String | POSIX-formatted relative path string |
| `date` / `time` | String | Substringed timestamp matrices |
| `city` / `state` | String | Parsed location designations |
| `category_list` | String | Stringified category code |
| `color` | String | Vectorized hex equivalent of HSV matrix |

*`outfit_{config}.csv` schema variances:*
| Field | Type | Description |
|---|---|---|
| `id` | Integer | Person sequence identifier (`id_person`) |
| `category_list` | String | Pipe-delimited sequence of internal category combinations |
| `color` | String | Hex representation of the dominant outfit item, determined by area ratio |

## 6. Matrix Visualization
**Target Script:** `visualize_matrices.py`
Consumes PyTorch autoencoder CSV outputs. Generates 8K resolution (7680x5760px) static scatter plots utilizing Matplotlib. Maps distributions via tab20 category indices or magma-scaled outfit item counts. Outputs encoded PNG renders to `data/feature_matrices`.

---

# Setup
Detailed setup instructions can be found in the README.md of [the repository](https://github.com/a-rabanus/dataviz_backend).

---

# Scanned Cities
To streamline the download process and save drive space we looked at specific pedestrian points of interes (POIs). [These plots](https://github.com/j002j/dataViz/tree/main/static/assets/city_bbox_plots) show the POIs for the 55 cities that were scanned. Düsseldorf for example had these download bounding boxes based on the POIs.
![Bounding Boxed Düsseldorf](https://github.com/j002j/dataViz/blob/main/static/assets/city_bbox_plots/hotspots_d%C3%BCsseldorf_nordrhein-westfalen_deutschland.png)

---

# Leanrings and Fails 
## Database
Initial iterations explored Dockerized PostgreSQL, but this introduced network latency and complexity during rapid iteration. The system was pivoted to SQLite3 operating in WAL (Write-Ahead Logging) mode to support concurrent multi-threaded writes.

Database fragmentation across multiple processing machines required a robust merge strategy. Standard Python iteration caused massive N+1 query bottlenecks. The solution utilized SQLite's `ATTACH DATABASE` command to execute an intra-engine relational merge. Natural key deduplication `(image_id, bbox_person)` was implemented within the SQL `LEFT JOIN` logic to safely map foreign keys across isolated environments without triggering `ON DELETE CASCADE` destruction.

## Optimizations
Throughout the development process of the backend pipelines we iterated through different methods of handleing the images, based on the hardware available. We had access to a few different systems, varying form a server with several GTX 1060 TI gpus, to PCs with RTX 4060 and even a high end server with dual RTX A4000 GPUs. On each system we had to implement different optimization tools, depending on the GPU architecture and system architecture, which caused problems in the database such as some filepaths being written for windows (eg. `D:\cropped_people\` vs `cropped_people/`) which made us have to clean up the database afterwards to get it all fitting.
