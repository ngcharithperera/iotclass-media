# MANIFEST-v4.1 correction
Counting check by the master: 37 shippable after v3 + 11 new passes = 48, but MANIFEST-v4 said 49.
Cause: `trace-commissioning-load-on-shared-routers` was withdrawn in v2 (label still overflows at 16:9 after 3 label re-specs; see CHANGES.tsv in wip-r9-social-2), but the v2 manifest recorded it as batch=withdrawn with use_version=v1, and my v3 builder only tested use_version. So MANIFEST-v3 and MANIFEST-v4 listed it as shippable (v3: 38 shippable / 17 withdrawn, while VERIFY-v3.json correctly said 37 / 18). Not posted anywhere.
MANIFEST-v4.1.tsv fixes the row: use_version=withdrawn. Result: 48 shippable (22 v1 + 15 v2 + 11 v4), 12 withdrawn. Earlier files are left as they are (new version only); use MANIFEST-v4.1.tsv.
