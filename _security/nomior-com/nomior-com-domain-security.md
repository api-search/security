---
api_specs:
- filename: nomior-com-alternative-data-api-openapi.yml
  format: yaml
  label: Nomior Alternative data API
  slug: nomior-com-alternative-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-alternative-data-api-openapi.yml
- filename: nomior-com-companies-api-openapi.yml
  format: yaml
  label: Nomior Companies API
  slug: nomior-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-companies-api-openapi.yml
- filename: nomior-com-filings-api-openapi.yml
  format: yaml
  label: Nomior Filings API
  slug: nomior-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-filings-api-openapi.yml
- filename: nomior-com-financials-api-openapi.yml
  format: yaml
  label: Nomior Financials API
  slug: nomior-com-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-financials-api-openapi.yml
- filename: nomior-com-government-api-openapi.yml
  format: yaml
  label: Nomior Government API
  slug: nomior-com-government-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-government-api-openapi.yml
- filename: nomior-com-insider-api-openapi.yml
  format: yaml
  label: Nomior Insider API
  slug: nomior-com-insider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-insider-api-openapi.yml
- filename: nomior-com-news-api-openapi.yml
  format: yaml
  label: Nomior News API
  slug: nomior-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-news-api-openapi.yml
- filename: nomior-com-people-api-openapi.yml
  format: yaml
  label: Nomior People API
  slug: nomior-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-people-api-openapi.yml
- filename: nomior-com-portfolios-api-openapi.yml
  format: yaml
  label: Nomior Portfolios API
  slug: nomior-com-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-portfolios-api-openapi.yml
- filename: nomior-com-reference-api-openapi.yml
  format: yaml
  label: Nomior Reference API
  slug: nomior-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-reference-api-openapi.yml
- filename: nomior-com-scores-api-openapi.yml
  format: yaml
  label: Nomior Scores API
  slug: nomior-com-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-scores-api-openapi.yml
- filename: nomior-com-screener-api-openapi.yml
  format: yaml
  label: Nomior Screener API
  slug: nomior-com-screener-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-screener-api-openapi.yml
- filename: nomior-com-tokens-api-openapi.yml
  format: yaml
  label: Nomior Tokens API
  slug: nomior-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomior-com/openapi/nomior-com-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nomior.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 10:33:10 2027 GMT
  host: nomior.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  6 22:44:49 2027 GMT
  host: invest.nomior.com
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
name: Nomior Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nomior, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Nomior
provider_slug: nomior-com
slug: nomior-com-domain-security
source_filename: nomior-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nomior.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:33:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: invest.nomior.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 22:44:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nomior.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nomior-com/security/nomior-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Data
- Finance
- Knowledge
---
