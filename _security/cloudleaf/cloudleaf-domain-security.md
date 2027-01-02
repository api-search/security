---
api_specs:
- filename: cloudleaf-token-api-openapi.yml
  format: yaml
  label: ParkourSC Token API
  slug: cloudleaf-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudleaf/openapi/cloudleaf-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: parkoursc.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 16 15:25:15 2027 GMT
  host: www.parkoursc.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 08:22:40 2027 GMT
  host: api.parkoursc.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ParkourSC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ParkourSC, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ParkourSC
provider_slug: cloudleaf
slug: cloudleaf-domain-security
source_filename: cloudleaf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.parkoursc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 15:25:15 2027 GMT\n  hsts: false\n- host: api.parkoursc.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 08:22:40 2027 GMT\n  hsts: false\ndomains:\n- domain: parkoursc.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudleaf/security/cloudleaf-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Supply Chain
- Artificial Intelligence
- Digital Twin
- Decision Intelligence
- Logistics
- Cloud
---
