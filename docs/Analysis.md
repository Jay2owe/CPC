# Centre-Particle Coincidence | Test whether centroids fall inside partners

[Use the Fiji interface](FIJI.md) | [Arguments](#arguments) | [Result object](#result-object) | [Worked example](#worked-example) | [Export CSV](#export-csv)

## Quick example

[Install the plugin](FIJI.md#install). [Download Practice.groovy](https://raw.githubusercontent.com/Jay2owe/CPC/main/demo/Practice.groovy) with **Save link as**. Open the file in the Fiji Script Editor, select **Language > Groovy** and click **Run**. The script creates its own input and prints the row count and first row. It requires no plots.

The script defines `analyze(a, b)`. To change settings, edit its opening lines. This is the complete wrapper around the plugin call.

```groovy
def analyze(a, b) {
    def result = cpc.CPC.run(a, b)
    def table = result.getSummaryTable()
    return [result: result, table: table]
}
```

## Arguments

These are the settings used in this example. Optional alternatives are marked separately.

| Input or setting | Meaning |
| --- | --- |
| `a, b` | Matching source and target label stacks with distinct positive object IDs. |
| `CPC.run(a, b)` | Standard paired comparison. Both directions are included. |

## Result object

`run.table` is an ImageJ ResultsTable ready for export. It has **2 rows** in this run. `run.result` holds the plugin output, including details outside the table. The following names apply to `r = run.result` unless stated otherwise. Optional outputs may be empty or unavailable.

| Member | Meaning |
| --- | --- |
| `getParameters()` | Effective settings. |
| `getImageCount(), getComparisonCount()` | Input and comparison counts. |
| `getDirectionResults()` | Measurements by source and target. |
| `getConsolidatedTable(), getSummaryTable()` | Individual observations and grouped counts respectively. |
| `getMultiTargetResults(), getMultiTargetPerObjectTables(), getMultiTargetSummaryTable()` | Joint comparisons when multiple targets are requested. |
| `getCentroidLabelMaps()` | Optional maps for checking the tested points. |

## Accessing results

Insert these lines immediately after `def run = analyze(a, b)` in [the script](../demo/Practice.groovy). Row indices start at zero. Use the exact column heading, including spaces and units.

```groovy
def r = run.result
println r.getComparisonCount()
println r.getConsolidatedTable().getRowAsString(0)
println run.table.getHeadings()
if (run.table.size()) {
    println run.table.getValue("Objects", 0)
}
```

## Worked example

Each centroid remains inside its shifted partner. Expect 100% in both directions despite a 75% volume overlap. This two-pixel shift differs from the separate Fiji tutorial dataset.

Selected columns from the practice CSV. For longer tables the first two rows and last row are shown.

| Image | vs | Objects | Colocalized | % Colocalized |
| --- | --- | --- | --- | --- |
| Source | Target | 4 | 4 | 100 |
| Target | Source | 4 | 4 | 100 |

To inspect all rows, uncomment `table.show("Measurements")` in the script.

## Export CSV

Insert this after the analysis call. The temporary filename prevents overwriting earlier results. The printed path identifies the saved file.

```groovy
def csv = File.createTempFile("measurements-", ".csv", new File(System.getProperty("user.home")))
run.table.saveAs(csv.path)
println csv.path
```

## Use your own data

Save the downloaded script in your home folder. In a **new** Groovy script, load its method without running the practice input. Replace the example paths or window titles with your own.

```groovy
def script = new GroovyShell(this.class.classLoader).parse(new File(System.getProperty("user.home"), "Practice.groovy"))
def a = ij.WindowManager.getImage("Source")
def b = ij.WindowManager.getImage("Target")
def run = script.analyze(a, b)
def r = run.result
println run.table.size()
```

## Troubleshooting

If opposite directions disagree, inspect the relative object sizes and centroid positions.
