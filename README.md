Readme
================

- [Data Sources](#data-sources)
- [Results](#results)
- [Technical Details](#technical-details)
- [Plots](#plots)
- [Cost effectiveness](#cost-effectiveness)
- [Full Data](#full-data)
- [Replicating my results](#replicating-my-results)
- [Erratum](#erratum)

# Data Sources

I’m buying a hard drive for backups, and I want to buy a drive that’s
not going to fail. I’m going to use data from
[BackBlaze](https://www.backblaze.com/b2/hard-drive-test-data.html#downloading-the-raw-hard-drive-test-data)
to assess drive reliability. Backblaze [did their own
analysis](https://www.backblaze.com/blog/backblaze-drive-stats-for-q3-2026/)
of drive failures, but I don’t like their approach for 2 reasons:

1.  Their “annualized failure rate”
    `Drive Failures / (Drive Days / 365)` assumes that failure rates are
    constant over time. E.g. this assumption means that observing 1
    drive for 100 days gives you the exact same information as observing
    100 drives for 1 day. If drives fail at a constant rate over time,
    this is fine, but I suspect that drives actually fail at a higher
    rate early in their lives. So their analysis is biased against newer
    drives.\
2.  I want to compute a confidence interval, so I can select a drive
    where we have enough observations to be very confident in a low
    failure rate. For example, if I have a model drive that’s been
    observed for one drive for 1 day with 0 failures, I probably don’t
    want to buy it, despite it’s zero percent failure rate. I’d rather
    buy a drive model thats been observed for 100 drives for 1000 days
    with one failure. [This blog
    post](https://www.evanmiller.org/how-not-to-sort-by-average-rating.html)
    has some good details on why confidence intervals are useful for
    sorting things.

# Results

I chose to order the drives by their expected 5 year survival rate. I
calculated a 95% confidence interval on the 5-year survival rate, and I
used that interval to sort the drives. Based on this analysis, the wdc
hms5c4040ble640 is the most reliable model in our data, with an
estimated 5-year survival rate that is at least 98.19%. (In other words,
if the Cox model below holds, we are 95% confident that at least 98.19%
of the wdc hms5c4040ble640’s will last at least 5 years. It holds only
roughly: the Kaplan-Meier estimate, which doesn’t need it, is 97.90%,
and for 7 of the 21 models with 1,000+ drives observed for 5 years, the
two methods’ 95% intervals don’t overlap).

Here are the top drives from this analysis, by size. (for example, many
manufacturers have drives in the 16TB range that are very reliable, but
I’m only showing the single best model in this size range).

| model | capacity_tb | N | drive_days | failures | years_97pct | surv_5yr_lo | surv_5yr | surv_5yr_hi |
|:---|:---|---:|---:|---:|:---|:---|:---|:---|
| wdc hms5c4040ble640 | 04 | 16348 | 41817671 | 455 | 7.0 | 98.19% | 98.35% | 98.49% |
| wdc wuh721414ale6l4 | 14 | 8871 | 17929867 | 271 | 5.1 | 97.12% | 97.44% | 97.72% |
| wdc huh721212ale600 | 12 | 2697 | 6624805 | 111 | 4.9 | 96.90% | 97.42% | 97.85% |
| wdc wuh721816ale6l4 | 16 | 27410 | 33471365 | 542 | 4.4 | 96.45% | 96.73% | 96.99% |
| wdc wuh722222ale6l4 | 22 | 50871 | 31143113 | 454 | 4.4 | 96.41% | 96.73% | 97.02% |
| st6000dx000 | 06 | 1939 | 4330559 | 100 | 3.8 | 95.61% | 96.37% | 97.01% |
| toshiba mg11aca24te | 24 | 16608 | 2843563 | 41 | 3.5 | 95.26% | 96.49% | 97.41% |
| wdc hds5c3030ala630 | 03 | 4664 | 6934573 | 150 | 3.5 | 95.19% | 95.89% | 96.49% |
| st8000nm000a | 08 | 250 | 328665 | 3 | 3.2 | 94.56% | 98.20% | 99.42% |
| toshiba mg10aca20te | 20 | 30279 | 11828273 | 268 | 3.0 | 94.20% | 94.85% | 95.42% |
| wdc wuh722626ale6l4 | 26 | 7237 | 1398441 | 35 | 2.1 | 91.62% | 93.91% | 95.60% |
| wdc hds722020ala330 | 02 | 4774 | 5675646 | 235 | 1.9 | 90.54% | 91.63% | 92.60% |
| st10000nm0086 | 10 | 1304 | 3770875 | 332 | 1.4 | 86.32% | 87.63% | 88.84% |
| st18000nm000j | 18 | 79 | 133298 | 11 | 0.9 | 77.52% | 86.67% | 92.46% |

Data details:

- **model** is the drive model.
- **capacity_tb** is the size of the drive.
- **N** is the number of unique drives in the analysis.
- **drive_days** is the total number of days that we’ve observed for
  drives of this model in the sample.
- **failures** is the number of failures observed so far.
- **years_97pct** is the lower bound of the 95% confidence interval of
  the time that 97% of the drives will outlast.
- **surv_5yr_lo** is the lower bound of the 95% confidence interval of
  the 5-year survival rate.
- **surv_5yr** is the 5-year survival rate.
- **surv_5yr_hi** is the upper bound of the 95% confidence interval of
  the 5-year survival rate.

# Technical Details

Survival analysis is a little weird, because you don’t observe the full
distribution of the data. This makes some traditional statistics
impossible to calculate. For example, until you observe every hard drive
in the sample fail, you can’t know the mean time to failure: if you have
one drive left that hasn’t failed, and becomes an outlier in survival
time, that might have a big impact on mean survival time. You won’t know
the true mean until that last drive fails.

Similarly, to find the median survival time, you need to wait for half
of the drives in your sample fail, which can take a decade or more!

Modern hard drives are **so reliable**, that even after 5+ years of
observation, we’ve barely observed the distribution of failures! (This
is a good thing, but it makes it hard to chose between drives!).

To compare models with different observational periods (e.g. 22 TB vs
4TB drives), I fit a [Cox Proportional Hazard
model](https://en.wikipedia.org/wiki/Proportional_hazards_model). This
enabled me to estimate 5 years survival rates for all of the drives, as
well as a confidence interval on that rate. The confidence interval
narrows as you observe more drives and as you observe those drives for a
longer time.

The Cox model is semi-parametric. It assumes a non-parametric, baseline
hazard rate that is the same for all drives. It then fits a single
parameter for each drive that is a multiple on that baseline hazard
rate. So every drive has the same “shape” for its survival curve, but
multiplied by a fixed coefficient per model that makes that “shape”
steeper or shallower.

# Plots

Here is a plot of the survival for each of the best drive models. Each
curve ends with the oldest drive we’ve observed (these are called
[Kaplan–Meier](https://en.wikipedia.org/wiki/Kaplan%E2%80%93Meier_estimator)
curves):

<img src="README_files/figure-gfm/km_curves-1.png" alt="" width="4200" />

The “proportional hazards” assumption from the Cox model allows us to
extend these curves and estimate survival times at 5 years for all of
the drives:

<img src="README_files/figure-gfm/cox_curves-1.png" alt="" width="4200" />

Note that the curves all have the same shape, but each model has a
different slope. Compare this plot to the Kaplan-Meier plot above: The
proportional hazards assumption works pretty well, but isn’t perfect.

# Cost effectiveness

[Hard drive prices](prices.csv) come from US listings that were live at
the listed price on 2026-12-15: new-condition eBay Buy It Now listings
located in the US (cheapest 10 per part number, excluding lots,
recertified units, and scam-cheap outliers), plus drive-reseller pages
that Claude Opus 5.5 web-search agents opened. Each price is the median
listing among the new ones (the cheaper of the two middle listings when
the count is even), and the model name links to that listing. Where no
new listing exists, the median comes from used or refurbished ones, and
the condition column says so. Every listing is in
[price_listings.csv](price_listings.csv); its condition column notes
special-order and low-stock listings. I use the price data to calculate
the cost to store 1TB of data for 5 years for each drive, limited to
drives with \>70% expected 5 year survival, as I want to buy drives that
are unlikely to fail on me. Note that listings sell out and prices
change, and some prices rest on one or two listings.

| model | price | condition | capacity_tb | surv_5yr_lower | cost_per_tb | cost_per_tb_5yr |
|:---|---:|:---|:---|---:|---:|---:|
| [wdc hms5c4040ble640](https://www.ebay.com/itm/376885516618) | 100.0 | used/refurb | 04 | 98.2 | 25.0 | 25.5 |
| [toshiba mg07aca14ta](https://www.aztekcomputers.com/mg07aca14ta-14tb-3-5-sata-hard-drive-toshiba/p) | 367.6 | new | 14 | 95.0 | 26.3 | 27.6 |
| [toshiba mg07aca14tey](https://www.newtownspares.com/mg07aca14tey/) | 395.0 | new | 14 | 89.8 | 28.2 | 31.4 |
| [wdc huh721212aln604](https://www.spaceboundsolutions.com/Product/557729-HGST-Ultrastar-He12-HUH721212ALN604-12TB-35-SATA-7200rpm-Internal-Hard-Drive) | 345.8 | new | 12 | 89.6 | 28.8 | 32.1 |
| [wdc hms5c4040ale640](https://www.newtownspares.com/hms5c4040ale640/) | 136.2 | new | 04 | 97.5 | 34.1 | 34.9 |
| [wdc wuh721816ale6l0](https://www.newtownspares.com/wuh721816ale6l0/) | 520.0 | new | 16 | 92.7 | 32.5 | 35.1 |
| [wdc wuh721414ale6l4](https://www.ebay.com/itm/407396678097) | 520.0 | new | 14 | 97.1 | 37.1 | 38.2 |
| [toshiba mg08aca16te](https://www.ebay.com/itm/168834291366) | 599.0 | new | 16 | 93.4 | 37.4 | 40.1 |
| [st14000nm001g](https://www.ebay.com/itm/389805532427) | 535.3 | new | 14 | 93.2 | 38.2 | 41.0 |
| [toshiba mg08aca16tey](https://www.ebay.com/itm/168834291366) | 599.0 | new | 16 | 88.0 | 37.4 | 42.6 |
| [wdc huh721212ale600](https://www.ebay.com/itm/168825082914) | 499.0 | new | 12 | 96.9 | 41.6 | 42.9 |
| [st16000nm001g](https://www.ebay.com/itm/389805534091) | 691.1 | new | 16 | 96.4 | 43.2 | 44.8 |
| [wdc hds722020ala330](https://www.ebay.com/itm/334948592536) | 83.2 | new | 02 | 90.5 | 41.6 | 45.9 |
| [st4000dm000](https://www.ebay.com/itm/188238056955) | 165.0 | new | 04 | 89.1 | 41.2 | 46.3 |
| [st6000dx000](https://harddiskdirect.com/st6000dx000-seagate-desktop-hard-drive.html) | 270.0 | new | 06 | 95.6 | 45.0 | 47.1 |
| [st12000nm0008](https://www.ebay.com/itm/168737413761) | 517.5 | new | 12 | 90.4 | 43.1 | 47.7 |
| [st16000nm002j](https://www.boosthardware.com/part/st16000nm002j) | 724.0 | new | 16 | 94.0 | 45.2 | 48.1 |
| [st14000nm000j](https://boosthardware.com/seagate/hard-drives/st14000nm000j-seagate-exos-14tb-enterprise-sata-6gbs-lff-7200rpm-512e-hdd) | 584.0 | new | 14 | 84.6 | 41.7 | 49.3 |
| [toshiba mg10aca20te](https://www.newtownspares.com/mg10aca20te/) | 986.0 | new | 20 | 94.2 | 49.3 | 52.3 |
| [st8000dm002](https://boosthardware.com/seagate/hard-drives/st8000dm002-seagate-barracuda-8tb-sata-6gbs-lff-7200rpm-512e-hdd) | 394.0 | new | 08 | 93.8 | 49.2 | 52.5 |
| [st12000nm001g](https://www.newtownspares.com/st12000nm001g/) | 599.8 | new | 12 | 95.1 | 50.0 | 52.6 |
| [st8000nm0055](https://www.ebay.com/itm/257822289641) | 390.0 | new | 08 | 91.9 | 48.7 | 53.1 |
| [toshiba mg08aca16ta](https://www.disctech.com/Toshiba-MG08-Series-MG08ACA16TA-16TB-4Kn-SATA-Hard-Drive) | 799.0 | new | 16 | 93.8 | 49.9 | 53.2 |
| [wdc wuh721816ale6l4](https://www.disctech.com/Western-Digital-UltraStar-DC-HC550-WUH721816ALE6L4-0F38462-16TB-3.5-7.2K-RPM-512e-SATA-6Gb-s-HDD) | 849.0 | new | 16 | 96.4 | 53.1 | 55.0 |
| [toshiba mg11aca24te](https://www.disctech.com/Toshiba-MG11ACA24TE-24TB-3.5-LFF-6Gbps-7.2K-RPM-512e-MG11-Series-SATA-Hard-Drive) | 1279.0 | new | 24 | 95.3 | 53.3 | 55.9 |
| [wdc hds723030ala640](https://www.ebay.com/itm/277644825181) | 150.0 | new | 03 | 88.7 | 50.0 | 56.4 |
| [st12000nm0007](https://www.ebay.com/itm/318787173338) | 595.0 | new | 12 | 87.2 | 49.6 | 56.9 |
| [st18000nm000j](https://www.ebay.com/itm/387400740183) | 799.0 | new | 18 | 77.5 | 44.4 | 57.3 |
| [st12000nm000j](https://www.ebay.com/itm/800877619637) | 640.0 | new | 12 | 91.3 | 53.3 | 58.4 |
| [toshiba mg09aca16te](https://www.ebay.com/itm/920070638331) | 774.0 | new | 16 | 82.0 | 48.4 | 59.0 |
| [st16000nm000j](https://www.ebay.com/itm/389805533983) | 706.5 | new | 16 | 74.5 | 44.2 | 59.3 |
| [st10000nm0086](https://www.ebay.com/itm/257760860717) | 525.0 | new | 10 | 86.3 | 52.5 | 60.8 |
| [wdc wuh722626ale6l4](https://www.ebay.com/itm/236953384910) | 1459.0 | new | 26 | 91.6 | 56.1 | 61.2 |
| [wdc hds5c3030ala630](https://www.ebay.com/itm/366869243142) | 180.0 | new | 03 | 95.2 | 60.0 | 63.0 |
| [st8000nm000a](https://www.ebay.com/itm/960024306639) | 477.3 | new | 08 | 94.6 | 59.7 | 63.1 |
| [wdc huh721212ale604](https://www.ebay.com/itm/397650470579) | 725.1 | new | 12 | 91.3 | 60.4 | 66.2 |
| [st10000nm001g](https://www.ebay.com/itm/318502546856) | 486.3 | new | 10 | 73.3 | 48.6 | 66.4 |
| [wdc huh728080ale600](https://www.disctech.com/Hitachi-Ultrastar-0F23267-HUH280ALE600-8TB-SATA-HDD) | 499.0 | new | 08 | 93.4 | 62.4 | 66.8 |
| [wdc wuh722222ale6l4](https://www.ebay.com/itm/185665633715) | 1459.0 | new | 22 | 96.4 | 66.3 | 68.8 |
| [st8000dm005](https://boosthardware.com/seagate/hard-drives/st8000dm005-seagate-barracuda-8tb-sata-6gbs-lff-7200rpm-512e-hdd) | 474.0 | new | 08 | 82.9 | 59.2 | 71.4 |
| [st24000nm002h](https://www.ebay.com/itm/357983054293) | 1395.0 | new | 24 | 78.4 | 58.1 | 74.2 |
| [wdc wd40efrx](https://harddiskdirect.com/wd40efrx-124234.html) | 230.0 | used/refurb | 04 | 77.5 | 57.5 | 74.2 |
| [toshiba hdwf180](https://www.disctech.com/Toshiba-X300-HDWF180XZSTA-8TB-SATA-Hard-Drive) | 499.0 | new | 08 | 70.2 | 62.4 | 88.9 |
| [wdc hus726040ale610](https://www.boosthardware.com/part/hus726040ale610) | 304.0 | new | 04 | 80.5 | 76.0 | 94.4 |
| [toshiba dt01aca300](https://www.ebay.com/itm/820325605032) | 200.0 | new | 03 | 70.2 | 66.7 | 95.0 |
| [wdc wd60efrx](https://www.ebay.com/itm/801041654045) | 492.6 | new | 06 | 77.6 | 82.1 | 105.8 |
| [wdc wd30efrx](https://www.disctech.com/Western-Digital-WD30EFRX-3000GB-SATA-Hard-Drive) | 289.0 | new | 03 | 73.6 | 96.3 | 130.9 |

According to this analysis, the most cost effective new drive is the
[toshiba
mg07aca14ta](https://www.aztekcomputers.com/mg07aca14ta-14tb-3-5-sata-hard-drive-toshiba/p),
which costs \$367.58 and has a 5 year survival rate of at least 95.0%.
This drive costs \$27.63 to store 1 TB for 5 years (this price includes
the probability of failure).

Again, the price data is probably incorrect, but its still an
interesting analysis.

# Full Data

Here are the full results for all drives, excluding drives that are less
than 2TB:

| model | capacity_tb | N | drive_days | failures | years_97pct | surv_5yr_lo | surv_5yr | surv_5yr_hi |
|:---|:---|---:|---:|---:|:---|:---|:---|:---|
| wdc hms5c4040ble640 | 04 | 16348 | 41817671 | 455 | 7.0 | 98.19% | 98.35% | 98.49% |
| wdc hms5c4040ale640 | 04 | 8716 | 18335148 | 254 | 5.6 | 97.48% | 97.77% | 98.03% |
| wdc wuh721414ale6l4 | 14 | 8871 | 17929867 | 271 | 5.1 | 97.12% | 97.44% | 97.72% |
| wdc huh721212ale600 | 12 | 2697 | 6624805 | 111 | 4.9 | 96.90% | 97.42% | 97.85% |
| wdc wuh721816ale6l4 | 16 | 27410 | 33471365 | 542 | 4.4 | 96.45% | 96.73% | 96.99% |
| wdc wuh722222ale6l4 | 22 | 50871 | 31143113 | 454 | 4.4 | 96.41% | 96.73% | 97.02% |
| st16000nm001g | 16 | 36695 | 50794158 | 911 | 4.3 | 96.37% | 96.60% | 96.81% |
| wdc hds5c4040ale630 | 04 | 2837 | 4790778 | 95 | 3.8 | 95.61% | 96.40% | 97.04% |
| st6000dx000 | 06 | 1939 | 4330559 | 100 | 3.8 | 95.61% | 96.37% | 97.01% |
| toshiba mg11aca24te | 24 | 16608 | 2843563 | 41 | 3.5 | 95.26% | 96.49% | 97.41% |
| wdc hds5c3030ala630 | 03 | 4664 | 6934573 | 150 | 3.5 | 95.19% | 95.89% | 96.49% |
| st12000nm001g | 12 | 13877 | 27546684 | 751 | 3.4 | 95.07% | 95.41% | 95.72% |
| toshiba mg07aca14ta | 14 | 39387 | 81874979 | 2364 | 3.4 | 95.02% | 95.21% | 95.40% |
| st8000nm000a | 08 | 250 | 328665 | 3 | 3.2 | 94.56% | 98.20% | 99.42% |
| toshiba mg10aca20te | 20 | 30279 | 11828273 | 268 | 3.0 | 94.20% | 94.85% | 95.42% |
| st16000nm002j | 16 | 474 | 639819 | 11 | 2.9 | 94.02% | 96.63% | 98.13% |
| toshiba mg08aca16ta | 16 | 41061 | 45254464 | 1275 | 2.9 | 93.83% | 94.16% | 94.47% |
| st8000dm002 | 08 | 10319 | 34296794 | 1461 | 2.8 | 93.78% | 94.11% | 94.42% |
| wdc huh728080ale600 | 08 | 1218 | 3306486 | 126 | 2.7 | 93.43% | 94.46% | 95.33% |
| toshiba mg08aca16te | 16 | 6685 | 10728606 | 358 | 2.7 | 93.37% | 94.00% | 94.57% |
| st14000nm001g | 14 | 11268 | 21969879 | 824 | 2.6 | 93.22% | 93.66% | 94.06% |
| wdc wuh721816ale6l0 | 16 | 3070 | 5215173 | 185 | 2.5 | 92.70% | 93.64% | 94.47% |
| toshiba md04aba400v | 04 | 150 | 378365 | 11 | 2.3 | 92.27% | 95.62% | 97.56% |
| st8000nm0055 | 08 | 15680 | 47551531 | 2622 | 2.2 | 91.87% | 92.19% | 92.50% |
| wdc wuh722626ale6l4 | 26 | 7237 | 1398441 | 35 | 2.1 | 91.62% | 93.91% | 95.60% |
| st12000nm000j | 12 | 1116 | 830047 | 22 | 2.1 | 91.34% | 94.20% | 96.15% |
| wdc huh721212ale604 | 12 | 14351 | 26490424 | 1291 | 2.1 | 91.27% | 91.72% | 92.14% |
| wdc hds722020ala330 | 02 | 4774 | 5675646 | 235 | 1.9 | 90.54% | 91.63% | 92.60% |
| st12000nm0008 | 12 | 21037 | 46490128 | 2761 | 1.9 | 90.39% | 90.74% | 91.07% |
| toshiba mg07aca14tey | 14 | 1059 | 1420036 | 65 | 1.8 | 89.78% | 91.88% | 93.59% |
| wdc huh721212aln604 | 12 | 11438 | 28720228 | 1959 | 1.7 | 89.65% | 90.09% | 90.51% |
| st4000dm000 | 04 | 37040 | 81504860 | 5790 | 1.7 | 89.07% | 89.36% | 89.64% |
| wdc hds723030ala640 | 03 | 1048 | 1495337 | 73 | 1.6 | 88.67% | 90.87% | 92.68% |
| toshiba mg08aca16tey | 16 | 5352 | 8944585 | 572 | 1.5 | 87.95% | 88.84% | 89.68% |
| st12000nm0007 | 12 | 38842 | 37773363 | 2323 | 1.4 | 87.21% | 87.71% | 88.19% |
| st10000nm0086 | 10 | 1304 | 3770875 | 332 | 1.4 | 86.32% | 87.63% | 88.84% |
| st14000nm000j | 14 | 516 | 304361 | 13 | 1.3 | 84.59% | 90.67% | 94.51% |
| st8000dm005 | 08 | 27 | 71890 | 3 | 1.1 | 82.95% | 93.99% | 98.05% |
| toshiba mg09aca16te | 16 | 1039 | 256888 | 12 | 1.1 | 81.97% | 89.22% | 93.78% |
| wdc hus726040ale610 | 04 | 55 | 71089 | 3 | 1.0 | 80.47% | 93.02% | 97.73% |
| wdc hds724040ale640 | 04 | 45 | 65106 | 2 | 0.9 | 79.54% | 94.19% | 98.54% |
| st24000nm002h | 24 | 10062 | 4530558 | 415 | 0.9 | 78.38% | 80.19% | 81.88% |
| wdc wd60efrx | 06 | 499 | 692834 | 72 | 0.9 | 77.59% | 81.72% | 85.23% |
| st18000nm000j | 18 | 79 | 133298 | 11 | 0.9 | 77.52% | 86.67% | 92.46% |
| wdc wd40efrx | 04 | 50 | 77099 | 4 | 0.8 | 77.51% | 90.61% | 96.43% |
| st16000nm000j | 16 | 186 | 100188 | 6 | 0.7 | 74.47% | 87.29% | 94.17% |
| st14000nm0138 | 14 | 1690 | 3000877 | 477 | 0.7 | 73.67% | 75.62% | 77.47% |
| wdc wd30efrx | 03 | 1335 | 1365902 | 174 | 0.7 | 73.57% | 76.73% | 79.62% |
| st10000nm001g | 10 | 29 | 45250 | 2 | 0.7 | 73.27% | 92.07% | 98.01% |
| toshiba hdwf180 | 08 | 69 | 109421 | 13 | 0.6 | 70.17% | 81.12% | 88.70% |
| toshiba dt01aca300 | 03 | 60 | 78820 | 7 | 0.6 | 70.16% | 84.05% | 92.20% |
| st4000dm005 | 04 | 90 | 96159 | 11 | 0.6 | 69.83% | 81.64% | 89.52% |
| st33000651as | 03 | 351 | 241851 | 31 | 0.5 | 66.60% | 74.95% | 81.78% |
| wdc hus728t8tale6l4 | 08 | 20 | 28602 | 1 | 0.4 | 64.96% | 93.37% | 99.07% |
| wdc huh728080ale604 | 08 | 98 | 140610 | 21 | 0.5 | 64.80% | 75.07% | 83.12% |
| st14000nm0018 | 14 | 80 | 104370 | 18 | 0.4 | 59.22% | 71.45% | 81.17% |
| wdc wd30ezrx | 03 | 500 | 149891 | 22 | 0.3 | 56.07% | 67.90% | 77.81% |
| wdc wd20efrx | 02 | 167 | 88330 | 15 | 0.3 | 52.64% | 67.24% | 79.13% |
| st4000dx000 | 04 | 222 | 305172 | 81 | 0.3 | 52.61% | 59.48% | 66.00% |
| st32000542as | 02 | 385 | 147014 | 33 | 0.2 | 47.45% | 58.41% | 68.60% |
| wdc hds723030ble640 | 03 | 10 | 14225 | 1 | 0.2 | 45.23% | 87.07% | 98.21% |
| st4000dm004 | 04 | 20 | 13694 | 1 | 0.1 | 39.71% | 84.68% | 97.89% |
| seagate barracuda ssd za2000cm10002 | 02 | 4 | 8370 | 1 | 0.1 | 35.27% | 82.46% | 97.59% |
| st14000nm002j | 14 | 26 | 11057 | 1 | 0.1 | 30.62% | 79.77% | 97.24% |
| st4000dm001 | 04 | 425 | 95868 | 34 | 0.1 | 28.28% | 39.81% | 52.58% |
| wdc wuh722016cle6l4 | 16 | 76 | 9020 | 1 | 0.1 | 26.06% | 76.66% | 96.84% |
| st12000nm0117 | 12 | 30 | 19255 | 10 | 0.1 | 21.04% | 40.57% | 63.63% |
| wdc hds723020bla642 | 02 | 11 | 9985 | 3 | 0.1 | 18.94% | 52.14% | 83.56% |
| st3000dm001 | 03 | 4707 | 2463925 | 1708 | 0.1 | 17.95% | 19.55% | 21.26% |
| st16000nm000g | 16 | 17 | 5796 | 1 | 0.0 | 13.23% | 63.57% | 95.23% |
| st16000nm002h | 16 | 39 | 5180 | 1 | 0.0 | 12.41% | 62.38% | 95.10% |
| st2000vn000 | 02 | 10 | 4920 | 2 | 0.0 | 6.77% | 38.46% | 84.32% |
| wdc wd30ezrs | 03 | 18 | 5421 | 2 | 0.0 | 6.41% | 37.57% | 84.10% |
| st2000dm001 | 02 | 8 | 2510 | 1 | 0.0 | 2.29% | 35.39% | 92.75% |
| st320005xxxx | 02 | 18 | 6256 | 7 | 0.0 | 0.64% | 5.72% | 36.52% |
| st4000dx002 | 04 | 7 | 2337 | 4 | 0.0 | 0.03% | 1.74% | 50.19% |
| st8000dm004 | 08 | 7 | 2823 | 7 | 0.0 | 0.01% | 0.37% | 19.25% |
| st2000dl001 | 02 | 12 | 1556 | 5 | 0.0 | 0.00% | 0.11% | 30.25% |
| st2000dl003 | 02 | 17 | 1278 | 8 | 0.0 | 0.00% | 0.00% | 1.61% |
| st12000nm002h | 12 | 4 | 591 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |
| toshiba mg11aca16te | 16 | 78 | 12702 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |
| wdc hus726040aln610 | 04 | 19 | 4515 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |
| samsung ssd 870 evo 2tb | 02 | 1 | 528 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |
| samsung ssd 860 pro 2tb | 02 | 4 | 1454 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |
| st12000nm003g | 12 | 29 | 17407 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |
| wdc hds5c3030ble630 | 03 | 1 | 1477 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |
| st6000dm004 | 06 | 3 | 2761 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |
| st6000dm001 | 06 | 15 | 17510 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |
| toshiba hdwe160 | 06 | 10 | 10437 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |
| st16000nm005g | 16 | 26 | 53732 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |
| wdc hms5c4040ble641 | 04 | 1 | 2174 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |
| wdc huh721010ale600 | 10 | 20 | 56544 | 0 | 0.0 | 0.00% | 100.00% | 100.00% |

Note that some drives have a very low sample size, which gives them a
very wide confidence interval. More data are needed for these drives to
draw conclusions about their survival rates.

# Replicating my results

[results/drive_dates.csv](results/drive_dates.csv) has the cleaned up
data from backblaze, with each drive by serial number, model, when it
was installed, when it was last observed, and whether it failed.

| serial_number   | capacity_tb | model          | min_date   | max_date   | failed |
|:----------------|------------:|:---------------|:-----------|:-----------|-------:|
| WD-WX21E42RW537 |         0.5 | wdc wd5000bpkt | 2014-02-14 | 2026-09-30 |      0 |
| WD-WX81A82J6604 |         0.5 | wdc wd5000bpkt | 2014-02-14 | 2026-09-30 |      0 |
| WD-WXA1E42VAT12 |         0.5 | wdc wd5000bpkt | 2014-02-14 | 2026-09-30 |      0 |
| WD-WXA1E42VAV48 |         0.5 | wdc wd5000bpkt | 2014-02-14 | 2026-09-30 |      0 |
| WD-WXC1A8277330 |         0.5 | wdc wd5000bpkt | 2014-02-14 | 2026-09-30 |      0 |
| WD-WXK1E72CZDF1 |         0.5 | wdc wd5000bpkt | 2014-02-14 | 2026-09-30 |      0 |
| WD-WXK1E72CZNX5 |         0.5 | wdc wd5000bpkt | 2014-02-14 | 2026-09-30 |      0 |
| WD-WX71EB3H9024 |         0.5 | wdc wd5000lpvx | 2014-03-08 | 2026-09-30 |      0 |
| WD-WX11AA3F9680 |         0.5 | wdc wd5000lpvx | 2014-03-12 | 2026-09-30 |      0 |
| WD-WXQ1E93MUVJ3 |         0.5 | wdc wd5000lpvx | 2014-03-13 | 2026-09-30 |      0 |

I use a [Makefile](Makefile) to automate the analysis. Run `make help`
for more info, or just run `make all` to download the data, unzip and
combine it, run the survival analysis and generate the
[README.md](README.md). The download is 30+ GB, so it takes a while, but
you only need to do it once.

An interesting note about this data: It’s 250+ GB uncompressed, and
contains a whole bunch of irrelevant information. It was very
interesting to me that I could compress a 250+ GB dataset to 28 Mb,
while still keeping **all** of the relevant information for modeling.
(In other words, this dataset was thousands of times larger than it
needed to be!). I think this is another example of how good data
structures are essential for data science.

# Erratum

I’m probably way over-thinking this, but it was fun to analyze the data.

There are some drives in this data I plan to avoid. For example, the
st3000dm001 has a 5 year survival of 19.6%. I’d be a little nervous to
buy this drive.
[Backblaze](https://www.backblaze.com/blog/3tb-hard-drive-failure/) has
a good analysis of issues with 3TB drives on their blog.

[![I nerd sniped
myself](https://imgs.xkcd.com/comics/nerd_sniping.png)](https://xkcd.com/356/)
