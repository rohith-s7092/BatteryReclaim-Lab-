# BatteryReclaim Lab

**[Open the BatteryReclaim Lab research calculator](https://batteryreclaimlab.com/)** · [Illustrated calculator guide](reports/calculator-guide.pdf)

Where does the lithium go after leaching, and how much product revenue would a recycling route need to cover its listed costs? I examined these questions in two literature-based studies of lithium iron phosphate (LFP) battery recycling.

| Study | Basis | Finding |
| --- | --- | --- |
| Lithium recovery | 1,000 kg of source black mass containing 29.0 kg of lithium | After assumed entrainment, purification, precipitation, isolation and washing losses, the model assigns 19.15 kg Li to candidate product, or 66.02% of feed lithium. |
| Pilot cost reconstruction | A separate paper's 2-tonne powder ledger | The source lists CNY 44,962.50 in costs and CNY 58,975 in historical revenue. Crediting 76.24% of each revenue stream would cover the listed costs. |

The first figure is modeled elemental lithium in a candidate product. Product purity and saleability require measurements. The second calculation uses historical prices and excludes additional site energy, labour and capital costs. The two studies describe different feedstocks and boundaries.

**[Work through the lithium balance](examples/lithium-balance.md)** · [Download the stage data](examples/lithium-balance.csv)

## Languages and engineering tools

| Language or tool | Contribution |
| --- | --- |
| Python | Calculated lithium balances and tested how changes in assumptions affect the results. |
| Microsoft Excel | Provided independent formula checks against the calculated balances. |
| MATLAB and CoolProp | Checked thermal calculations against pure-water properties. |

### Study sources

- [Selective leaching study](https://doi.org/10.1007/s40831-026-01568-y)
- [Pilot process study](https://doi.org/10.11949/0438-1157.20240004)

## Engineering reports

[Unified engineering report](reports/engineering-report.pdf) · [Technical review](reports/technical-review.pdf)

The reports document the literature inputs, model boundaries and sensitivity cases. The later arithmetic closeout gives a 76.24% common revenue-credit threshold on the reported two-tonne basis, before omitted plant costs.

![Pilot break-even sensitivity under alternative product revenue credits](figures/pilot-break-even.png)

## Technical poster

![BatteryReclaim Lab technical poster, October 2026. Open the image to read it at full size.](figures/technical-poster.png)

BatteryReclaim Lab technical poster, October 2026. Open the image to read it at full size.

## Follow the calculations

![Study 1 tracks lithium from the feed through the assumed downstream losses.](figures/lithium-balance.png)

Study 1 tracks lithium from the feed through the assumed downstream losses.

![Study 2 reconstructs the pathway reported for the pilot process.](figures/pilot-process.png)

Study 2 reconstructs the pathway reported for the pilot process.

![MATLAB thermal cross-checks use pure-water properties as a reference.](figures/thermal-crosscheck.png)

MATLAB thermal cross-checks use pure-water properties as a reference.

For access to my working files or permission to reuse my original materials, [Contact me on LinkedIn](https://www.linkedin.com/in/rohith-s-ragavan/). Published research is available under the terms stated by its publisher.
