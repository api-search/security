---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rks-gov.net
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
- host: opendata.rks-gov.net
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: opendata.rks-gov.net (Kosovo Open Data) [offline] Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for opendata.rks-gov.net (Kosovo Open Data) [offline], probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: opendata.rks-gov.net (Kosovo Open Data) [offline]
provider_slug: opendata-rks-gov-net
slug: opendata-rks-gov-net-domain-security
source_filename: opendata-rks-gov-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opendata.rks-gov.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: rks-gov.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opendata-rks-gov-net/security/opendata-rks-gov-net-domain-security.yml
summary_line: DMARC
tags:
- Open Data
- CKAN
- Data Catalog
- Government Data
- National Government
- Kosovo
- Europe
- Offline
---
