---
api_specs:
- filename: moodys-corporation-authentication-api-openapi.yml
  format: yaml
  label: Moody's Corporation Authentication API
  slug: moodys-corporation-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moodys-corporation/openapi/moodys-corporation-authentication-api-openapi.yml
- filename: moodys-corporation-baskets-api-openapi.yml
  format: yaml
  label: Moody's Corporation Baskets API
  slug: moodys-corporation-baskets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moodys-corporation/openapi/moodys-corporation-baskets-api-openapi.yml
- filename: moodys-corporation-catalog-api-openapi.yml
  format: yaml
  label: Moody's Corporation Catalog API
  slug: moodys-corporation-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moodys-corporation/openapi/moodys-corporation-catalog-api-openapi.yml
- filename: moodys-corporation-health-api-openapi.yml
  format: yaml
  label: Moody's Corporation Health API
  slug: moodys-corporation-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moodys-corporation/openapi/moodys-corporation-health-api-openapi.yml
- filename: moodys-corporation-jobs-api-openapi.yml
  format: yaml
  label: Moody's Corporation Jobs API
  slug: moodys-corporation-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moodys-corporation/openapi/moodys-corporation-jobs-api-openapi.yml
- filename: moodys-corporation-orders-api-openapi.yml
  format: yaml
  label: Moody's Corporation Orders API
  slug: moodys-corporation-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moodys-corporation/openapi/moodys-corporation-orders-api-openapi.yml
- filename: moodys-corporation-reference-api-openapi.yml
  format: yaml
  label: Moody's Corporation Reference API
  slug: moodys-corporation-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moodys-corporation/openapi/moodys-corporation-reference-api-openapi.yml
- filename: moodys-corporation-search-api-openapi.yml
  format: yaml
  label: Moody's Corporation Search API
  slug: moodys-corporation-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moodys-corporation/openapi/moodys-corporation-search-api-openapi.yml
- filename: moodys-corporation-series-api-openapi.yml
  format: yaml
  label: Moody's Corporation Series API
  slug: moodys-corporation-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moodys-corporation/openapi/moodys-corporation-series-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: moodys.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - postman
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: moodysanalytics.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  5 23:59:59 2027 GMT
  host: www.moodys.com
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
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: hub.moodysanalytics.com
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
- cert_expires: Jan 23 23:59:59 2027 GMT
  host: api.economy.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Moody's Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moody''s, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Moody's
provider_slug: moodys-corporation
slug: moodys-corporation-domain-security
source_filename: moodys-corporation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.moodys.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: hub.moodysanalytics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.economy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: moodys.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - postman\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: moodysanalytics.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moodys-corporation/security/moodys-corporation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Analytics
- Catastrophe Risk
- Climate Risk
- Compliance
- Credit Ratings
- Economic Data
- ESG
- Financial Data
- KYC
- Risk Management
- Fortune 1000
---
