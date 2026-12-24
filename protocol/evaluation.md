# Evaluation protocol

## Image partitions

**UATD.** Use the official Training, Test_1 and Test_2 partitions, named train, test1 and test2 in this release. A file name can recur in different partitions. Join the [image list](../splits/uatd/images.csv) and [object index](../splits/uatd/objects.csv) by partition and image_id. Match each BMP to the XML with the same stem. Use XML xmin, ymin, xmax, ymax as x, y, x + width, y + height in pixels, with no extra pixel added. The object index contains 12,296, 1,170 and 1,157 valid boxes respectively. It omits 11, 2 and 3 degenerate XML entries. Index objects before filtering.

**Marine Debris.** Use the 1,868 PNGs and corresponding BoxAnnotations XMLs in the water-tank segmentation subset. Use the x, y, w, h fields from the box annotations. Exclude Wall. Use [the fixed image split](../splits/debris/images.csv), generated once with partition seed 42. The training set contains 2,209 target boxes and the test set contains 617. Use the [object index](../splits/debris/objects.csv) as the authoritative selection. Do not infer boxes from segmentation masks. Keep images without eligible targets in the evaluation population.

## Construct an episode

- Partition the ten classes using the dataset and split columns of [classes.csv](../splits/classes.csv). All UATD splits share the same image partitions.
- For base training retain only training instances whose class has role base. Drop images left with no base objects. UATD splits 1, 2 and 3 use 6,534, 6,300 and 5,406 base-training images respectively. DEBRIS uses 1,278.
- Choose a manifest by dataset, split, shot and support_draw. It contains exactly K boxes per class. Keep only the listed annotations, even when another instance from the same class occurs in a selected image. An image may contribute multiple selected objects. Do not resample the novel subset for the all-class stage.
- Reuse the method-specific base model across shots and draws within a split. Start each adaptation independently. The test set always covers all ten classes. Use the final checkpoint and all four draws. UATD test1 and test2 are separate evaluations of the same fitted models.
- Model comparisons pair the same support choices. The [seed table](../seeds/training.csv) distinguishes the support draw from training RNGs. TFA and SonoDAPT share adaptation seeds for UATD 10-shot and all DEBRIS runs. At the other UATD shot counts the recorded adaptation seeds differ by method. Use the listed seeds for the corresponding method. The manifests fix sample identity independently of sampling-library versions.

## Model comparison

The main CNN group consists of TFA, DeFRCN, FADI, DiGeo, VFA, ECEA and SonoDAPT. They use ResNet-101 with their native detector architectures, 14,000 base updates and 6,200 adaptation updates. TFA and SonoDAPT use 4,000 novel and 2,200 joint updates. FADI uses the same counts for association and discrimination. DiGeo trains a 4,000-update prior shared across draws within a split and shot, then distills for 2,200 updates. DeFRCN, VFA and ECEA use single-stage adaptation. Include DeFRCN and ECEA online calibration and disable the COCO-specific CLIP refinement of VFA. FT-FSOD is a separate vision–language reference, adapted directly on the same all-class support instances using two 50-epoch stages without sonar base training.

For the reference SonoDAPT detector, use the ImageNet-initialized ResNet-101 FPN model, SGD with momentum 0.9, weight decay 0.0001 and two images per update. The base learning rate is 0.0025, decayed by 10 at updates 9,000 and 12,000. Adaptation stages each start at 0.001 with 10 warm-up updates, decayed by 10 at 3,200 and 1,800 respectively. Resize the short side to 800 pixels at test with maximum long side 1,333. See the paper for method-specific details.

## Detection scores

Use COCO-style bounding-box evaluation on the original image grid, all object sizes and at most 100 detections per image. Report percentages. For each category, AP averages interpolated precision across the 101 recall levels at each of ten IoU thresholds from 0.50 to 0.95 in increments of 0.05. AP50 and AP75 use only the specified IoU.

| Class group | IoU 0.50–0.95 | IoU 0.50 | IoU 0.75 |
|---|---|---|---|
| All ten | AP | AP50 | AP75 |
| Seven base | bAP | bAP50 | bAP75 |
| Three novel | nAP | nAP50 | nAP75 |

Within a group, each category receives equal weight regardless of instance count. Average each metric over four draws and compute the sample standard deviation with divisor 3. For method differences, subtract within a draw first. The descriptive 95% interval for the four paired differences is their mean plus or minus 3.182 times their sample standard deviation divided by 2.

For each test set, average equally over the 15 UATD settings (three splits by five shots) or five DEBRIS settings. Compute HM as 2 × bAP × nAP / (bAP + nAP) using the unrounded macro means. Rank CNN methods separately from FT-FSOD. Keep full precision until presentation.
