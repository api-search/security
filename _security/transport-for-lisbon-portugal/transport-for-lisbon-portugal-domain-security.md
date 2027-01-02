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
  dnssec: true
  dnssec_validated: false
  domain: city-platform.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: emel.city-platform.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Transport for Lisbon, Portugal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transport for Lisbon, Portugal, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Transport for Lisbon, Portugal
provider_slug: transport-for-lisbon-portugal
slug: transport-for-lisbon-portugal-domain-security
source_filename: transport-for-lisbon-portugal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emel.city-platform.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: city-platform.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transport-for-lisbon-portugal/security/transport-for-lisbon-portugal-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Transportation
- Public APIs
---
