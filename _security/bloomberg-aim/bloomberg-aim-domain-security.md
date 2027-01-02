---
api_specs:
- filename: bloomberg-aim-broker-strategies-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Broker Strategies API
  slug: bloomberg-aim-broker-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-broker-strategies-api-openapi.yml
- filename: bloomberg-aim-catalogs-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Catalogs API
  slug: bloomberg-aim-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-catalogs-api-openapi.yml
- filename: bloomberg-aim-distributions-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Distributions API
  slug: bloomberg-aim-distributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-distributions-api-openapi.yml
- filename: bloomberg-aim-field-lists-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Field Lists API
  slug: bloomberg-aim-field-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-field-lists-api-openapi.yml
- filename: bloomberg-aim-field-search-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Field Search API
  slug: bloomberg-aim-field-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-field-search-api-openapi.yml
- filename: bloomberg-aim-fills-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Fills API
  slug: bloomberg-aim-fills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-fills-api-openapi.yml
- filename: bloomberg-aim-historical-data-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Historical Data API
  slug: bloomberg-aim-historical-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-historical-data-api-openapi.yml
- filename: bloomberg-aim-instruments-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Instruments API
  slug: bloomberg-aim-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-instruments-api-openapi.yml
- filename: bloomberg-aim-intraday-data-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Intraday Data API
  slug: bloomberg-aim-intraday-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-intraday-data-api-openapi.yml
- filename: bloomberg-aim-orders-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Orders API
  slug: bloomberg-aim-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-orders-api-openapi.yml
- filename: bloomberg-aim-reference-data-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Reference Data API
  slug: bloomberg-aim-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-reference-data-api-openapi.yml
- filename: bloomberg-aim-replies-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Replies API
  slug: bloomberg-aim-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-replies-api-openapi.yml
- filename: bloomberg-aim-requests-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Requests API
  slug: bloomberg-aim-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-requests-api-openapi.yml
- filename: bloomberg-aim-routes-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Routes API
  slug: bloomberg-aim-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-routes-api-openapi.yml
- filename: bloomberg-aim-teams-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Teams API
  slug: bloomberg-aim-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-teams-api-openapi.yml
- filename: bloomberg-aim-triggers-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Triggers API
  slug: bloomberg-aim-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-triggers-api-openapi.yml
- filename: bloomberg-aim-universes-api-openapi.yml
  format: yaml
  label: Bloomberg AIM Universes API
  slug: bloomberg-aim-universes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-aim/openapi/bloomberg-aim-universes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:reportvuln@bloomberg.net"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bloomberg.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: bloomberg.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: developer.bloomberg.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: www.bloomberg.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bloomberg AIM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bloomberg AIM, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bloomberg AIM
provider_slug: bloomberg-aim
slug: bloomberg-aim-domain-security
source_filename: bloomberg-aim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bloomberg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: null\n- host: developer.bloomberg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.bloomberg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bloomberg.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:reportvuln@bloomberg.net\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 4\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bloomberg-aim/security/bloomberg-aim-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Data
- Market Data
- Order Management
- Portfolio Management
- Trading
---
