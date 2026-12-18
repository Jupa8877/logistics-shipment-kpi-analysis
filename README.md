# Logistics Shipment Tracking & KPI Analysis

**Jun Park | International Logistics & Supply Chain Analytics**

An Excel-based portfolio case study showing how shipment-level data can be used to monitor transportation performance, identify recurring exceptions, and prioritize operational improvements.

## Performance dashboard

![Validated logistics KPI dashboard](images/validated_kpi_summary.png)

### KPI summary

| Metric | Result | Definition |
|---|---:|---|
| Shipments analyzed | 1,200 | Shipment records |
| On-time arrival | 79.1% (949 / 1,200) | Actual arrival (ATA) on or before ETA |
| Average planned lead time | 4.0 days | ETA minus shipment-ready date |
| Delay flag rate | 15.3% (183 / 1,200) | Records with status marked Delayed |
| Documentation error rate | 19.9% (239 / 1,200) | Records flagged for documentation error |

The case study uses a 2025 portfolio dataset. Results are illustrative and are not presented as verified performance of any named company or previous employer. On-time arrival and the delay flag rate use different definitions; neither measures OTIF (in-full delivery).

## Key findings and operational recommendations

- **Carrier performance:** Delay flag rates range from 13.4% to 16.3%. Review the higher-rate carriers by lane, volume and exception type before making routing decisions.
- **Seasonal performance:** On-time arrival ranges from 87.5% in April to 68.5% in December (grouped by pickup month). Review capacity and scheduling ahead of peak periods.
- **Documentation quality:** Shipper-level documentation error rates range from 16.7% to 23.2%. Prioritize document verification and investigate repeat exceptions. March has the highest monthly error rate (27.4%, grouped by cargo-ready month).
- **Operational follow-up:** Track ETA/ATA, carrier status, documentation readiness, and shipment exceptions; communicate delays proactively and measure the impact of process changes.

## Project files

| File | Purpose |
|---|---|
| [Excel shipment tracker and KPI workbook](data/shipment_tracking_with_kpis.xlsx) | Original 1,200-record workbook with shipment data, formulas, and dashboard |
| [Excel dashboard PDF](dashboard/Logistics_KPI_Dashboard.pdf) | Original two-page dashboard export |
| [Logistics coordinator portfolio (Word)](documentation/Logistics_Coordinator_Portfolio.docx) | Logistics competency overview, shipment tracking, exception handling and communication approach |
| [Validated KPI summary](images/validated_kpi_summary.png) | Recalculated visual summary accompanying this README |

## Analytical workflow

1. Organize shipment-level records, including carrier, shipper, pickup date, ETA, ATA, documentation status and exceptions.
2. Define and calculate on-time arrival, planned lead time, delay flags and documentation error flags.
3. Compare carriers and shippers, and track monthly changes using Excel formulas.
4. Validate aggregate figures against shipment-level records and recommend operational follow-up.

**Skills demonstrated:** Microsoft Excel, AVERAGEIFS, COUNTIFS, data quality checks, transportation KPI monitoring, carrier performance analysis, trend analysis, operational reporting, exception management and process improvement.

## Data validation note

The README and validated summary use independently reconciled results from the workbook's Data worksheet. The original Excel and PDF are preserved as provided. In the original dashboard, the shipper documentation-error breakout references the delay flag (column S) instead of the documentation-error flag (column T). The corrected summary uses column T; the correct rates are Amazon 20.3%, Walmart 23.2%, CVS 22.4%, Target 16.7%, and Costco 17.1%. The original processing-time label is clarified here as planned lead time because the source formula subtracts shipment-ready date from ETA.

## Author

Jun Park • [LinkedIn](https://linkedin.com/in/junparkcseng) • [GitHub](https://github.com/Jupa8877)
