---
api_specs:
- filename: sovrn-account-api-openapi.yml
  format: yaml
  label: Sovrn Account API
  slug: sovrn-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrn/openapi/sovrn-account-api-openapi.yml
- filename: sovrn-ai-orchestration-api-openapi.yml
  format: yaml
  label: Sovrn Ai Orchestration API
  slug: sovrn-ai-orchestration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrn/openapi/sovrn-ai-orchestration-api-openapi.yml
- filename: sovrn-bid-api-openapi.yml
  format: yaml
  label: Sovrn Bid API
  slug: sovrn-bid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrn/openapi/sovrn-bid-api-openapi.yml
- filename: sovrn-link-api-openapi.yml
  format: yaml
  label: Sovrn Link API
  slug: sovrn-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrn/openapi/sovrn-link-api-openapi.yml
- filename: sovrn-merchant-group-summaries-api-openapi.yml
  format: yaml
  label: Sovrn Merchant Group Summaries API
  slug: sovrn-merchant-group-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrn/openapi/sovrn-merchant-group-summaries-api-openapi.yml
- filename: sovrn-product-coupons-api-openapi.yml
  format: yaml
  label: Sovrn Product Coupons API
  slug: sovrn-product-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrn/openapi/sovrn-product-coupons-api-openapi.yml
- filename: sovrn-reporting-api-openapi.yml
  format: yaml
  label: Sovrn Reporting API
  slug: sovrn-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrn/openapi/sovrn-reporting-api-openapi.yml
- filename: sovrn-reports-api-openapi.yml
  format: yaml
  label: Sovrn Reports API
  slug: sovrn-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrn/openapi/sovrn-reports-api-openapi.yml
- filename: sovrn-sites-api-openapi.yml
  format: yaml
  label: Sovrn Sites API
  slug: sovrn-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrn/openapi/sovrn-sites-api-openapi.yml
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
  domain: sovrn.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Apr  3 22:05:42 2027 GMT
  host: www.sovrn.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 22:01:55 2027 GMT
  host: developer.sovrn.com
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
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: mcp.sovrn.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sovrn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sovrn, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sovrn
provider_slug: sovrn
slug: sovrn-domain-security
source_filename: sovrn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sovrn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 22:05:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.sovrn.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 22:01:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.sovrn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sovrn.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sovrn/security/sovrn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AdTech
- Advertising
- Monetization
- Affiliate Marketing
- Programmatic
- Publishers
- Commerce
- Data
- Reporting
- Product Data
- Agent-Native
---
