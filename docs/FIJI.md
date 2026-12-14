# Centre-Particle Coincidence

Count object centres inside another label.

[Run in Fiji](#run-in-fiji) | [Read and save results](#read-and-save-results) | [Worked example](#worked-example) | [Automation](#automation) | [Numerical results and CSV](Analysis.md)

## Install

In Fiji open **Help > Update... > Manage update sites**. Enable the site at `https://sites.imagej.net/Center-Particle-Coincidence/` or add it with **Add unlisted site**. Apply changes and restart Fiji. Check for **Plugins > CPC > Centre-Particle Coincidence**.

## Prepare your data

Use the two labelled stacks in the [practice dataset](../demo/README.md). Keep their original IDs.

## Run in Fiji

1. Open **Plugins > CPC > Centre-Particle Coincidence**.
2. Select the two open label images as A and B.
3. Choose both directions and an empty auto-save folder. Run and inspect the summary.

## Settings

Direction selects whose centres are tested. A centre hit counts once regardless of the number of overlapping voxels.

## Read and save results

Open CPC/Objects/CPC_Summary.csv for pairwise totals. Use the corresponding per-object CSV to identify which centres hit a target. Match IDs to source labels.

## Worked example

In the supplied example, 3 of 4 A centres fall in B (75%). Only 1 of 4 B centres falls in A (25%). Check the hit rows in each direction.

### Example output

Each centroid remains inside its shifted partner. Expect 100% in both directions despite a 75% volume overlap. This two-pixel shift differs from the separate Fiji tutorial dataset.

| Image | vs | Objects | Colocalized | % Colocalized |
| --- | --- | --- | --- | --- |
| Source | Target | 4 | 4 | 100 |
| Target | Source | 4 | 4 | 100 |

[Reproduce this table with the practice script](Analysis.md#worked-example).

## Automation

[Run a self-contained Groovy example and export measurements](Analysis.md).

Open **Plugins > New > Macro** in Fiji. Replace Label A and Label B with open window titles. For the supplied images, run the [practice macro](../demo/run_demo.ijm) from its original folder. Paste the command and choose **Run**.

```java
run("Centre-Particle Coincidence", "image1=[Label A] image2=[Label B]");
```

## Troubleshooting

If a visually overlapping object is missed, inspect the centre position. Partial overlap alone need not include the centre.

## Command reference

- **Plugins > CPC > Centre-Particle Coincidence**
