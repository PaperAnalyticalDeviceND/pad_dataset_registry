# `NIRAntibiotics_PADFusion_v4.0` Dataset

> **Renamed (2026-12-11).** This entry was first published (2026-12-05) as `FHI360_Subset_PADFusion_v4.0`. The old name was misleading: the set contains no FHI 360 data. All cards were made in the Lieberman Lab and are held in the PAD server project "NIR Antibiotics". Only the name changed; the files, labels, split and md5 hashes are identical. The earlier entries `FHI360_Subset_PADFusion_v2.0` and `v3.0` keep their published names.

The expanded-card successor to `FHI360_Subset_PADFusion_v3.0`: 2326 PAD card images of 393 physical cards, four antibiotic APIs at eleven concentration levels (0 to 100% in steps of 10) plus a lactose 0% control, with a fixed card-grouped two-way split. It is the training and test set of the current drug-identification and concentration CNNs of the [`PaperAnalyticalDeviceND/model_fusion`](https://github.com/PaperAnalyticalDeviceND/model_fusion) project, where it is called the "drop9" set.

One entry serves both tasks: `sample_name` is the drug-identification label and `quantity` is the concentration label.

## Description

### Data distribution

| Split | Images | Unique sample IDs |
|---|---:|---:|
| dev | 1851 | 312 |
| test | 475 | 81 |

Every image of a card is in exactly one split (393 cards, none in both). There is no validation split: the project trains on `dev` for a fixed number of epochs and uses `test` for reporting only, with no model selection on it. Users who need a validation set should carve it out of `dev` by `sample_id`.

#### Class distribution (images)

| class | #dev | #test | #total |
|---|---:|---:|---:|
| amoxicillin | 441 | 114 | 555 |
| ciprofloxacin | 451 | 121 | 572 |
| doxycycline | 464 | 120 | 584 |
| isoniazid | 474 | 114 | 588 |
| lactose | 21 | 6 | 27 |
| #total | 1851 | 475 | 2326 |

#### Concentration levels

| quantity (%) | dev images | test images | dev cards | test cards |
|---|---:|---:|---:|---:|
| 0 | 21 | 6 | 4 | 1 |
| 10 | 187 | 46 | 31 | 8 |
| 20 | 187 | 47 | 31 | 8 |
| 30 | 178 | 45 | 31 | 8 |
| 40 | 180 | 45 | 30 | 8 |
| 50 | 178 | 47 | 30 | 8 |
| 60 | 191 | 47 | 32 | 8 |
| 70 | 190 | 50 | 32 | 8 |
| 80 | 182 | 48 | 31 | 8 |
| 90 | 176 | 47 | 30 | 8 |
| 100 | 181 | 47 | 30 | 8 |

`lactose` is the only 0% class and is small by design: it is the zero-API control. Lactose is also the diluent of every mixture, so a card at N% is N% drug and the rest lactose. Each card carries one drug at one level.

#### Dataset visualizations

![Class distribution by split](./figs/class_distribution.png)

![Camera vs drug heatmap](./figs/camera_drug_heatmap.png)

![Cards per drug and concentration, dev](./figs/cards_drug_quantity_dev.png)

![Cards per drug and concentration, test](./figs/cards_drug_quantity_test.png)

Cameras: `Google Pixel 3a` 1174, `iPad` 1152 images. Each card has 3 to 9 images (median 6); 390 of 393 cards were photographed with both devices.

### What's in the metadata

| Column | Description |
|---|---|
| `id` | Upstream PAD image ID on `pad.crc.nd.edu` |
| `sample_id` | Physical card ID (PAD#, from the card's QR code) |
| `sample_name` | Lowercase drug class (`amoxicillin`, `ciprofloxacin`, `doxycycline`, `isoniazid`, `lactose`) |
| `quantity` | API concentration as integer percent (0, 10, ..., 100) |
| `camera_type_1` | Raw upstream camera string |
| `url` | Full HTTPS URL to the processed (rectified) PNG on the PAD server |
| `hashlib_md5` | Lowercase hex md5 of the PNG file bytes |
| `image_name` | `<id>__<sample_id>__<sample_name>__<quantity>.png` |
| `card_set` | Extension. `original` = the 205 cards photographed in April 2026 (they include all 85 cards of v2.0/v3.0); `new` = the 188 cards photographed in August 2026 |
| `upstream_sample_name` | Extension. The `sample_name` stored in the PAD database for this image (2026-12-05) |
| `upstream_quantity` | Extension. The `quantity` stored in the PAD database for this image (2026-12-05) |

### Labels

`sample_name` and `quantity` are the project's curated labels, carried in its split definition file. **They do not come from the PAD database.** In the database (project "NIR Antibiotics") the capture app's fields are wrong for many of these images: `sample_name` differs from the curated label on 124 of 2326 images and `quantity` on 2095 (the app stores 100 by default). The two `upstream_*` columns record the database values so the difference is traceable. Do not rebuild labels from the PAD API.

### Naming of the 0% class

The 0% control is pure lactose. Earlier entries (`FHI360_Subset_PADFusion_v2.0`, `v3.0`), the first release of this entry (2026-12-05) and the project's own files and model outputs call this class `cellulose` / `Cellulose`. That name is wrong; the cards are the same 5 lactose cards (27 images). The drug-identification model's output class `Cellulose` therefore means lactose.

### Why "drop9"

The source split had 2335 images. Nine were removed because the server's rectification of the card failed (the processed image is misaligned), leaving 2326. The removed images:

| id | sample_id | sample_name | quantity | split |
|---|---:|---:|---:|---:|
| 60231 | 88109 | Amoxicillin | 80 | dev |
| 54633 | 90996 | Amoxicillin | 30 | dev |
| 54634 | 90996 | Amoxicillin | 30 | dev |
| 54651 | 91042 | Amoxicillin | 20 | dev |
| 54673 | 91063 | Amoxicillin | 10 | test |
| 54467 | 91263 | Ciprofloxacin | 30 | dev |
| 54366 | 91271 | Ciprofloxacin | 100 | dev |
| 54474 | 91430 | Ciprofloxacin | 30 | dev |
| 54425 | 91471 | Ciprofloxacin | 60 | test |

### Relation to v3.0

501 of the 503 images of `FHI360_Subset_PADFusion_v3.0` are in this set with identical md5 hashes. The other two are among the nine removed images. The split is new: v4.0 is a two-way split over 393 cards and is not an extension of the v3.0 three-way assignment, so a card may be in a different split than in v3.0. Do not mix the splits of the two versions.

Unlike v2.0 and v3.0, which carry five concentration buckets (0, 20, 50, 80, 100), v4.0 keeps all eleven prepared levels.

## Reference results

Both models: ResNet50 (ImageNet weights, preprocessing inside the model), input = processed image cropped to (71, 359)-(707, 849) and resized to 454 x 454, no augmentation, 40 epochs, one seed, trained on `dev`, lactose (0%) images repeated x9 in training. The concentration model uses a global-average-pooling head and Adam at 1e-5. Reported on `test` (475 images, 81 cards).

**Drug identification** (5 classes; the model's class `Cellulose` is scored as `lactose`): 475 of 475 test images and 81 of 81 cards (majority vote) correct.

**Concentration** (11-class softmax; the estimate is the probability-weighted mean of the levels, never clipped): image MAE 11.70 percentage points, card-mean MAE 10.04, exact level 0.322, within one level 0.634. Per nominal level, images:

| nominal % | images | cards | pred_mean | pred_SD | bias | MAE |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 6 | 1 | 2.4 | 1.7 | 2.4 | 2.4 |
| 10 | 46 | 8 | 18.4 | 4.6 | 8.4 | 8.4 |
| 20 | 47 | 8 | 21.8 | 6.6 | 1.8 | 4.4 |
| 30 | 45 | 8 | 36.2 | 16.0 | 6.2 | 10.4 |
| 40 | 45 | 8 | 42.1 | 13.7 | 2.1 | 11.5 |
| 50 | 47 | 8 | 55.0 | 13.9 | 5.0 | 11.9 |
| 60 | 47 | 8 | 63.5 | 10.5 | 3.5 | 8.4 |
| 70 | 50 | 8 | 67.7 | 16.2 | -2.3 | 12.7 |
| 80 | 48 | 8 | 76.3 | 11.5 | -3.7 | 9.4 |
| 90 | 47 | 8 | 68.5 | 17.8 | -21.5 | 21.5 |
| 100 | 47 | 8 | 80.5 | 16.1 | -19.5 | 19.5 |

`bias` is predicted minus nominal. The model under-reads the top levels. These are single-seed numbers; seed-to-seed spread of the image MAE is about 2 percentage points.

Trained weights are released from the project repository as `drugid-drop9-v1` and `conc-drop9-v1`. That repository is private; the releases are available to collaborators on request.

## Source and build

Built by [`registry/build_padfusion_v4.py`](https://github.com/PaperAnalyticalDeviceND/model_fusion/blob/main/registry/build_padfusion_v4.py) in the model_fusion repository from `Data/PAD/pad_quantity_split_definition_drop9.csv`. Project notes: [Experiment 29b: CNN on expanded cards](https://github.com/PaperAnalyticalDeviceND/model_fusion/wiki/Experiment-29b-CNN-Expanded-Cards).

## Citation

If you use this dataset, cite the PAD project (https://padproject.nd.edu) and this registry entry by name and version.
