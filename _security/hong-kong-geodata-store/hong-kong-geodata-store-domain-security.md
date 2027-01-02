---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: geodata.gov.hk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: geodata.gov.hk
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hong Kong GeoData Store Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hong Kong GeoData Store, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Hong Kong GeoData Store
provider_slug: hong-kong-geodata-store
slug: hong-kong-geodata-store-domain-security
source_filename: hong-kong-geodata-store-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geodata.gov.hk\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: geodata.gov.hk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hong-kong-geodata-store/security/hong-kong-geodata-store-domain-security.yml
summary_line: DMARC
tags:
- Geocoding
- Public APIs
---
