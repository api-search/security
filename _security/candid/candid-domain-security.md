---
api_specs:
- filename: candid-lookup-api-openapi.yml
  format: yaml
  label: Candid Lookup API
  slug: candid-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candid/openapi/candid-lookup-api-openapi.yml
- filename: candid-essentials-api-openapi.yml
  format: yaml
  label: Candid Essentials API
  slug: candid-essentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candid/openapi/candid-essentials-api-openapi.yml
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
  domain: candid.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: candid.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 12:29:13 2027 GMT
  host: developer.candid.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: api.candid.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Candid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Candid, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Candid
provider_slug: candid
slug: candid-domain-security
source_filename: candid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: candid.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\n- host: developer.candid.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 12:29:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.candid.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: candid.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/candid/security/candid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Charities
- Donations
- Non-Profit
- Philanthropy
- Foundations
- Grants
- 990s
- Demographics
---
