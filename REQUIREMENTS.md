# Requirements: trendkit

Contract-level requirements. Measurement requirements follow the estate
measurement standard (MS-1..MS-12): every crate declares its blast-radius
tier, and "not measured" is only allowed when documented here.

## Measurement tier (MS-1)

| Crate | Tier | Why | N/A items |
|-------|------|-----|-----------|
| trendkit | T2 | trend crawler CLI and report surface | MS-5, MS-6: no hot path or service |
| trendkit-core | T2 | trend sources and app layer over the signalkit engine | MS-5, MS-6, MS-7: no hot path, service or binary |
| trendkit-profile | T2 | personal relevance profile and weighting | MS-5, MS-6, MS-7: no hot path, service or binary |
