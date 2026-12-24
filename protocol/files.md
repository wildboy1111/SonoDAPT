# Data dictionary

Paths are relative to the release root. All split IDs use the numbering in the paper. The UATD partition with ball, plane and square cage as novel classes is Split 2. DEBRIS has a single split. IDs are local to the specified dataset and image partition.

## Inputs

| File | Meaning |
|---|---|
| [splits/classes.csv](../splits/classes.csv) | Dataset, paper split, category ID and name, and base/novel role |
| splits/{dataset}/images.csv | One row per image with partition, image ID, original file name and number of eligible objects before class filtering |
| splits/{dataset}/objects.csv | One row per included box with annotation ID, image ID, XML object position and category ID |
| [support/index.csv](../support/index.csv) | One row per dataset, split, K and draw. The manifest column gives the file path from the release root |
| support/{dataset}/splitN/Kshot/drawS.csv | One row per selected training object. Keep the listed rows in their given order. For a novel-only stage select rows with role novel |
| [seeds/training.csv](../seeds/training.csv) | One row per support set. The base column identifies the reference base seed. Separate novel and all columns give the actual TFA and SonoDAPT training RNGs |

**Object matching.** For a selected file, read the corresponding original XML. The first object element in document order has xml_object_1based = 1. Count all object elements, including any that will be filtered out. Match the category name ignoring case. Read the box as described in [evaluation.md](evaluation.md). Index lists preserve the benchmark selection without copying the raw annotations. Check the file version if any file name, object position or category fails to match. For a generic COCO reader, use the partition-specific image_id as the image ID and annotation_id as the annotation ID. Never use the same numeric ID to join two different partitions.

**Support and training seeds.** support_draw is the support seed identifier 1 through 4. Use the CSV membership as definitive. There is no assumption that setting a training RNG to the draw number will recreate the same list. The reference stage seeds are the base, sonodapt_novel and sonodapt_all columns. FADI maps the two adaptation stages to association and discrimination. The DiGeo prior uses the base seed and draw 1, followed by draw-specific distillation. Single-stage methods use the final-stage seed. FT-FSOD has no sonar base stage.

## Benchmark scores

| File | Unique key or aggregation |
|---|---|
| [results/per_draw.csv](../results/per_draw.csv) | dataset, split, evaluation, shot, method, support_draw |
| [results/by_setting.csv](../results/by_setting.csv) | Same key without support_draw. Nine means and nine sample standard deviations with suffix _sd |
| [results/macro.csv](../results/macro.csv) | dataset, evaluation, method. The settings column counts split and shot combinations |

Scores are percentages. Each UATD run contributes two evaluations of the same model. These evaluations do not constitute two independent training draws.
