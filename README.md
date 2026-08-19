# Price wedge estimates

Data releases for [pricewedge.com](https://pricewedge.com).

Estimates from Binsbergen, Boons, Opp and Tamoni, "Dynamic Asset (Mis)Pricing:
Build-up versus Resolution Anomalies," *Journal of Financial Economics*.

**The data lives in [Releases](https://github.com/pricewedge/data/releases), not in
this repository.** Each release is one vintage, published as Parquet and gzipped
CSV. Release URLs are permanent: new vintages are added rather than replacing
old ones, so a paper citing a specific file keeps resolving.

A price wedge is the log deviation of a firm's market value from its
informationally efficient value — positive means overpriced, negative
underpriced. Securities are identified by CRSP PERMNO; CRSP name and ticker
identifiers are licensed and are not redistributed here.

The code that produces these files is at
[pricewedge/site](https://github.com/pricewedge/site).
