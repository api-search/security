---
api_specs:
- filename: aishub-stations-api-openapi.yml
  format: yaml
  label: AISHub Stations API
  slug: aishub-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aishub/openapi/aishub-stations-api-openapi.yml
- filename: aishub-vessel-positions-api-openapi.yml
  format: yaml
  label: AISHub Vessel Positions API
  slug: aishub-vessel-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aishub/openapi/aishub-vessel-positions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aishub.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 21:33:07 2027 GMT
  host: www.aishub.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 21:33:07 2027 GMT
  host: data.aishub.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AISHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AISHub, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AISHub
provider_slug: aishub
slug: aishub-domain-security
source_filename: aishub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aishub.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 21:33:07 2027 GMT\n  hsts: false\n- host: data.aishub.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 21:33:07 2027 GMT\n  hsts: false\ndomains:\n- domain: aishub.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aishub/security/aishub-domain-security.yml
summary_line: TLSv1.3
tags:
- Vessel Tracking
- Maritime
- AIS
- Shipping
- Geospatial
- Data Sharing
---
