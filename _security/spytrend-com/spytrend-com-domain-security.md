---
api_specs:
- filename: spytrend-com-ads-api-openapi.yml
  format: yaml
  label: Spytrend Ads API
  slug: spytrend-com-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spytrend-com/openapi/spytrend-com-ads-api-openapi.yml
- filename: spytrend-com-entities-api-openapi.yml
  format: yaml
  label: Spytrend Entities API
  slug: spytrend-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spytrend-com/openapi/spytrend-com-entities-api-openapi.yml
- filename: spytrend-com-trends-api-openapi.yml
  format: yaml
  label: Spytrend Trends API
  slug: spytrend-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spytrend-com/openapi/spytrend-com-trends-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: spytrend.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: spytrend.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 15 13:56:58 2027 GMT
  host: spytrend.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 27 09:37:20 2027 GMT
  host: mcp.spytrend.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Spytrend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spytrend, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Spytrend
provider_slug: spytrend-com
slug: spytrend-com-domain-security
source_filename: spytrend-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spytrend.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 13:56:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.spytrend.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 09:37:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: spytrend.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: spytrend.com\n\
  \      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/spytrend-com/security/spytrend-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Ad research
- Media Buying
- Ad Spy
- Content AI
- Influencer Data
- E-commerce Intelligence
- Search arbitrage
- Startup Intelligence
---
