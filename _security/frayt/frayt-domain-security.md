---
api_specs:
- filename: frayt-match-estimates-api-openapi.yml
  format: yaml
  label: FRAYT match estimates API
  slug: frayt-match-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frayt/openapi/frayt-match-estimates-api-openapi.yml
- filename: frayt-matches-api-openapi.yml
  format: yaml
  label: FRAYT Matches API
  slug: frayt-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frayt/openapi/frayt-matches-api-openapi.yml
- filename: frayt-oauth-api-openapi.yml
  format: yaml
  label: FRAYT OAUTH API
  slug: frayt-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frayt/openapi/frayt-oauth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: frayt.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
  - hubspot
  - openai
hosts:
- cert_expires: Jan 29 00:54:40 2027 GMT
  host: www.frayt.com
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
- cert_expires: Mar 11 13:57:57 2027 GMT
  host: api.frayt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FRAYT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FRAYT, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: FRAYT
provider_slug: frayt
slug: frayt-domain-security
source_filename: frayt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.frayt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 00:54:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.frayt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 13:57:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: frayt.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  - hubspot\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/frayt/security/frayt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Last Mile Delivery
- Logistics
- Couriers
- On-Demand Delivery
- Shipping
- Freight
- Supply Chain
- Transportation
- Third Party Logistics
- Delivery Tracking
- Webhook
---
