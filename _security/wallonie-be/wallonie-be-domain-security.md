---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wallonie.be
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- host: geoportail.wallonie.be
  https: false
  https_record:
    present: false
- cert_expires: Feb  9 04:41:33 2027 GMT
  host: metawal.wallonie.be
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  7 07:16:19 2027 GMT
  host: geoservices.wallonie.be
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Géoportail de la Wallonie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Géoportail de la Wallonie, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Géoportail de la Wallonie
provider_slug: wallonie-be
slug: wallonie-be-domain-security
source_filename: wallonie-be-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geoportail.wallonie.be\n  https_record:\n    present: false\n  https: false\n- host: metawal.wallonie.be\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:41:33 2027 GMT\n  hsts: false\n- host: geoservices.wallonie.be\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 07:16:19 2027 GMT\n  hsts: false\ndomains:\n- domain: wallonie.be\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wallonie-be/security/wallonie-be-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Government
- Geospatial
- OGC
- INSPIRE
- Open Data
- Belgium
- Maps
---
