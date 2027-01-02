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
  domain: energizer.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - docusign
  - google
hosts:
- cert_expires: Jan 13 15:34:59 2027 GMT
  host: www.energizer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.energizer.com
  https: false
  https_record:
    present: false
- host: api.energizer.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Energizer Holdings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Energizer Holdings, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Energizer Holdings
provider_slug: energizer-holdings
slug: energizer-holdings-domain-security
source_filename: energizer-holdings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.energizer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 15:34:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.energizer.com\n  https_record:\n    present: false\n  https: false\n- host: api.energizer.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: energizer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - docusign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/energizer-holdings/security/energizer-holdings-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Consumer Products
- Batteries
- Chargers
- Lighting
- OEM
- Industrial
- Sustainability - Consumer Products - Batteries
---
