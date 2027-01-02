---
api_specs:
- filename: groww-authentication-api-openapi.yml
  format: yaml
  label: Groww Authentication API
  slug: groww-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groww/openapi/groww-authentication-api-openapi.yml
- filename: groww-historical-data-api-openapi.yml
  format: yaml
  label: Groww Historical Data API
  slug: groww-historical-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groww/openapi/groww-historical-data-api-openapi.yml
- filename: groww-live-data-api-openapi.yml
  format: yaml
  label: Groww Live Data API
  slug: groww-live-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groww/openapi/groww-live-data-api-openapi.yml
- filename: groww-margin-api-openapi.yml
  format: yaml
  label: Groww Margin API
  slug: groww-margin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groww/openapi/groww-margin-api-openapi.yml
- filename: groww-orders-api-openapi.yml
  format: yaml
  label: Groww Orders API
  slug: groww-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groww/openapi/groww-orders-api-openapi.yml
- filename: groww-portfolio-api-openapi.yml
  format: yaml
  label: Groww Portfolio API
  slug: groww-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groww/openapi/groww-portfolio-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: groww.in
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Mar 23 10:18:04 2027 GMT
  host: groww.in
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 23 10:18:04 2027 GMT
  host: api.groww.in
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Groww Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Groww, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Groww
provider_slug: groww
slug: groww-domain-security
source_filename: groww-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: groww.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 10:18:04 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.groww.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 10:18:04 2027 GMT\n  hsts: null\ndomains:\n- domain: groww.in\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/groww/security/groww-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Trading
- Investing
- Stock Broking
- Market Data
- Algorithmic Trading
- India
---
