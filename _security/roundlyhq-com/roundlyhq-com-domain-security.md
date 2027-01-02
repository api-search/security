---
api_specs:
- filename: roundlyhq-com-api-openapi.json
  format: json
  label: US RN Labor Market API API
  slug: us-rn-labor-market-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roundlyhq-com/openapi/_original/roundlyhq-com-api-openapi.json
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
  domain: roundlyhq.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 03:39:45 2027 GMT
  host: roundlyhq.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: US RN Labor Market (Roundly) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US RN Labor Market (Roundly), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: US RN Labor Market (Roundly)
provider_slug: roundlyhq-com
slug: roundlyhq-com-domain-security
source_filename: roundlyhq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roundlyhq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:39:45 2027 GMT\n  hsts: false\ndomains:\n- domain: roundlyhq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roundlyhq-com/security/roundlyhq-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Nursing
- Healthcare
- Labor Market
---
