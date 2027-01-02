---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: descarteslabs.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Dec 31 15:31:47 2026 GMT
  host: www.descarteslabs.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Descartes Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Descartes Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Descartes Labs
provider_slug: descartes-labs
slug: descartes-labs-domain-security
source_filename: descartes-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.descarteslabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 15:31:47 2026 GMT\n  hsts: false\ndomains:\n- domain: descarteslabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/descartes-labs/security/descartes-labs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Geospatial
- Geospatial Intelligence
- Earth Observation
- Satellite Imagery
- Remote Sensing
- Raster
- Vectors
- GIS
- Machine Learning
- Geospatial Analytics
- Agriculture
- Mining
- Energy
- Defense
- Climate
- Acquired
- Earth One
- Earth Daily
- Discontinued
---
