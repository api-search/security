---
api_specs:
- filename: h1-cost-estimates-api-openapi.yml
  format: yaml
  label: H1 Cost Estimates API
  slug: h1-insights-cost-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h1/openapi/h1-cost-estimates-api-openapi.yml
- filename: h1-filters-api-openapi.yml
  format: yaml
  label: H1 Filters API
  slug: h1-insights-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h1/openapi/h1-filters-api-openapi.yml
- filename: h1-focus-area-endpoints-api-openapi.yml
  format: yaml
  label: H1 Focus Area Endpoints API
  slug: h1-insights-focus-area-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h1/openapi/h1-focus-area-endpoints-api-openapi.yml
- filename: h1-locations-api-openapi.yml
  format: yaml
  label: H1 Locations API
  slug: h1-insights-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h1/openapi/h1-locations-api-openapi.yml
- filename: h1-networks-api-openapi.yml
  format: yaml
  label: H1 Networks API
  slug: h1-insights-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h1/openapi/h1-networks-api-openapi.yml
- filename: h1-organizations-api-openapi.yml
  format: yaml
  label: H1 Organizations API
  slug: h1-insights-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h1/openapi/h1-organizations-api-openapi.yml
- filename: h1-price-transparency-api-openapi.yml
  format: yaml
  label: H1 Price Transparency API
  slug: h1-insights-price-transparency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h1/openapi/h1-price-transparency-api-openapi.yml
- filename: h1-providers-api-openapi.yml
  format: yaml
  label: H1 Providers API
  slug: h1-insights-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h1/openapi/h1-providers-api-openapi.yml
- filename: h1-reference-endpoints-api-openapi.yml
  format: yaml
  label: H1 Reference Endpoints API
  slug: h1-insights-reference-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h1/openapi/h1-reference-endpoints-api-openapi.yml
- filename: h1-tins-api-openapi.yml
  format: yaml
  label: H1 TI Ns API
  slug: h1-insights-tins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h1/openapi/h1-tins-api-openapi.yml
- filename: h1-virtual-care-platforms-api-openapi.yml
  format: yaml
  label: H1 Virtual Care Platforms API
  slug: h1-insights-virtual-care-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h1/openapi/h1-virtual-care-platforms-api-openapi.yml
- filename: h1-price-transparency-v2-api-openapi.yml
  format: yaml
  label: H1 Price Transparency v2 API
  slug: h1-price-transparency-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/h1/openapi/h1-price-transparency-v2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: h1.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: h1.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  9 11:33:38 2027 GMT
  host: h1.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 16:45:23 2027 GMT
  host: h1.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: ribbon.readme.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: H1 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for H1, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: H1
provider_slug: h1
slug: h1-domain-security
source_filename: h1-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: h1.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 11:33:38 2027 GMT\n  hsts: false\n- host: h1.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:45:23 2027 GMT\n  hsts: false\n- host: ribbon.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: h1.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: h1.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/h1/security/h1-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- United States
- Life Sciences
- Provider Data
- Healthcare API
- Price Transparency
- Eligibility
- Network Intelligence
- Digital Health
- Pharma
---
