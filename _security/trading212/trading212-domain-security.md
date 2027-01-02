---
api_specs:
- filename: trading212-accounts-api-openapi.yml
  format: yaml
  label: Trading 212 Accounts API
  slug: trading212-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trading212/openapi/trading212-accounts-api-openapi.yml
- filename: trading212-historical-events-api-openapi.yml
  format: yaml
  label: Trading 212 Historical events API
  slug: trading212-historical-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trading212/openapi/trading212-historical-events-api-openapi.yml
- filename: trading212-instruments-api-openapi.yml
  format: yaml
  label: Trading 212 Instruments API
  slug: trading212-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trading212/openapi/trading212-instruments-api-openapi.yml
- filename: trading212-orders-api-openapi.yml
  format: yaml
  label: Trading 212 Orders API
  slug: trading212-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trading212/openapi/trading212-orders-api-openapi.yml
- filename: trading212-pies-deprecated-api-openapi.yml
  format: yaml
  label: Trading 212 Pies (Deprecated) API
  slug: trading212-pies-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trading212/openapi/trading212-pies-deprecated-api-openapi.yml
- filename: trading212-positions-api-openapi.yml
  format: yaml
  label: Trading 212 Positions API
  slug: trading212-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trading212/openapi/trading212-positions-api-openapi.yml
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
  domain: trading212.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - openai
hosts:
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: trading212.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 16:03:31 2027 GMT
  host: docs.trading212.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 12:00:54 2027 GMT
  host: live.trading212.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trading 212 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trading 212, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Trading 212
provider_slug: trading212
slug: trading212-domain-security
source_filename: trading212-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trading212.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: null\n- host: docs.trading212.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:03:31 2027 GMT\n  hsts: false\n- host: live.trading212.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:00:54 2027 GMT\n  hsts: null\ndomains:\n- domain: trading212.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - openai\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trading212/security/trading212-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Investing
- Finance
- Trading
- Stocks
- Portfolio
- Commission-Free
- ISA
---
