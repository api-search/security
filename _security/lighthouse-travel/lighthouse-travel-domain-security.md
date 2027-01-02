---
api_specs:
- filename: lighthouse-travel-demand-api-openapi.yml
  format: yaml
  label: Lighthouse Demand API
  slug: lighthouse-travel-demand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighthouse-travel/openapi/lighthouse-travel-demand-api-openapi.yml
- filename: lighthouse-travel-hotels-api-openapi.yml
  format: yaml
  label: Lighthouse Hotels API
  slug: lighthouse-travel-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighthouse-travel/openapi/lighthouse-travel-hotels-api-openapi.yml
- filename: lighthouse-travel-market-insight-api-openapi.yml
  format: yaml
  label: Lighthouse Market Insight API
  slug: lighthouse-travel-market-insight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighthouse-travel/openapi/lighthouse-travel-market-insight-api-openapi.yml
- filename: lighthouse-travel-markets-api-openapi.yml
  format: yaml
  label: Lighthouse Markets API
  slug: lighthouse-travel-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighthouse-travel/openapi/lighthouse-travel-markets-api-openapi.yml
- filename: lighthouse-travel-parity-api-openapi.yml
  format: yaml
  label: Lighthouse Parity API
  slug: lighthouse-travel-parity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighthouse-travel/openapi/lighthouse-travel-parity-api-openapi.yml
- filename: lighthouse-travel-ranking-api-openapi.yml
  format: yaml
  label: Lighthouse Ranking API
  slug: lighthouse-travel-ranking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighthouse-travel/openapi/lighthouse-travel-ranking-api-openapi.yml
- filename: lighthouse-travel-rates-api-openapi.yml
  format: yaml
  label: Lighthouse Rates API
  slug: lighthouse-travel-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighthouse-travel/openapi/lighthouse-travel-rates-api-openapi.yml
- filename: lighthouse-travel-reviews-api-openapi.yml
  format: yaml
  label: Lighthouse Reviews API
  slug: lighthouse-travel-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lighthouse-travel/openapi/lighthouse-travel-reviews-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "Digicert.com"
  - 0 issue "Digicert.com"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:security@mylighthouse.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mylighthouse.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - miro
  - slack
hosts:
- cert_expires: Jan 31 21:53:42 2027 GMT
  host: www.mylighthouse.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  5 16:49:08 2027 GMT
  host: api.mylighthouse.com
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
name: Lighthouse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lighthouse, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lighthouse
provider_slug: lighthouse-travel
slug: lighthouse-travel-domain-security
source_filename: lighthouse-travel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mylighthouse.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 21:53:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mylighthouse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 16:49:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mylighthouse.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"Digicert.com\"\n  - 0 issue \"Digicert.com\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:security@mylighthouse.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - miro\n  - slack\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lighthouse-travel/security/lighthouse-travel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hospitality
- Hotels
- Travel
- Revenue Management
- Market Intelligence
- Business Intelligence
- Pricing
- Rate Shopping
- Competitive Intelligence
- Distribution
- Parity
- Channel Manager
- Demand Forecasting
- Software-as-a-Service
- Artificial Intelligence
---
