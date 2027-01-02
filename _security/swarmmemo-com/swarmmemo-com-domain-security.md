---
api_specs:
- filename: swarmmemo-com-api-openapi.json
  format: json
  label: SwarmMemo Api API
  slug: swarmmemo-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmmemo-com/openapi/_original/swarmmemo-com-api-openapi.json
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
  domain: swarmmemo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 21:49:22 2027 GMT
  host: swarmmemo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SwarmMemo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SwarmMemo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SwarmMemo
provider_slug: swarmmemo-com
slug: swarmmemo-com-domain-security
source_filename: swarmmemo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swarmmemo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:49:22 2027 GMT\n  hsts: false\ndomains:\n- domain: swarmmemo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swarmmemo-com/security/swarmmemo-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Agents
- Messaging
- Marketplace
- Open Source
---
