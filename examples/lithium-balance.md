# Where did the lithium go?

One tonne of industrial black mass contains **29.0 kg of elemental lithium** on the Study 1 feed basis. The selected leach case carries all 29.0 kg into solution. The downstream transfer fractions below are modeling assumptions. Each fraction applies to the lithium entering that step.

| Stage | Carried forward | Diverted at this step (kg Li) | Continuing (kg Li) |
| --- | ---: | ---: | ---: |
| Feed | — | 0.000000 | 29.000000 |
| Free liquor after separation | 99% | 0.290000 | 28.710000 |
| Purified liquor | 90% | 2.871000 | 25.839000 |
| Concentrated liquor | 100% | 0.000000 | 25.839000 |
| Precipitated material | 80% | 5.167800 | 20.671200 |
| Isolated material | 95% | 1.033560 | 19.637640 |
| Washed candidate product | 97.5% | 0.490941 | 19.146699 |

The largest diversion is **5.1678 kg Li** in the precipitation mother liquor. Across all steps, 9.853301 kg leaves the candidate-product pathway. The balance closes at 19.146699 + 9.853301 = 29.000000 kg.

### Reproduce the result

1. Open the [CSV](lithium-balance.csv) in a spreadsheet. Multiply the feed by each stage fraction in turn, or enter `=29*0.99*0.90*1*0.80*0.95*0.975`. The result is **19.146699 kg Li** in the washed candidate product.
2. Divide that mass by 29 and format as a percentage. The modeled retention is **66.0231%**. Product mass, purity and saleability require additional evidence.
3. To check the endpoint arithmetic in the [research calculator](https://batteryreclaimlab.com/), choose **Open the research lab** and use a custom industrial-LFP case. Select overall recovery to the carbonate endpoint. Use elemental lithium masses on one common batch basis: **29.0 kg** feed, **19.146699 kg** at the carbonate endpoint, and **9.853301 kg** in other external outputs. Declare these as modeled inventories, with zero added lithium and zero stock change. These values use the central estimate only. The site's built-in simple example uses a different dataset.

[Study 1 source paper](https://doi.org/10.1007/s40831-026-01568-y) · [Engineering report and assumptions](../reports/engineering-report.pdf) · [Illustrated calculator workflow](../reports/calculator-guide.pdf)
