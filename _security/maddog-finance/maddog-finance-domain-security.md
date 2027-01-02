---
api_specs:
- filename: maddog-finance-access-api-openapi.yml
  format: yaml
  label: MADDOG Access API
  slug: maddog-finance-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddog-finance/openapi/maddog-finance-access-api-openapi.yml
- filename: maddog-finance-backtesting-api-openapi.yml
  format: yaml
  label: MADDOG Backtesting API
  slug: maddog-finance-backtesting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddog-finance/openapi/maddog-finance-backtesting-api-openapi.yml
- filename: maddog-finance-market-data-api-openapi.yml
  format: yaml
  label: MADDOG Market data API
  slug: maddog-finance-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddog-finance/openapi/maddog-finance-market-data-api-openapi.yml
- filename: maddog-finance-market-statistics-api-openapi.yml
  format: yaml
  label: MADDOG Market statistics API
  slug: maddog-finance-market-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddog-finance/openapi/maddog-finance-market-statistics-api-openapi.yml
- filename: maddog-finance-service-api-openapi.yml
  format: yaml
  label: MADDOG Service API
  slug: maddog-finance-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddog-finance/openapi/maddog-finance-service-api-openapi.yml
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
  domain: maddog.finance
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 17:59:06 2027 GMT
  host: maddog.finance
  hsts: false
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
- cert_expires: Feb  9 17:58:17 2027 GMT
  host: api.maddog.finance
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MADDOG Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MADDOG, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: MADDOG
provider_slug: maddog-finance
slug: maddog-finance-domain-security
source_filename: maddog-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: maddog.finance\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:59:06 2027 GMT\n  hsts: false\n- host: api.maddog.finance\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:58:17 2027 GMT\n  hsts: null\ndomains:\n- domain: maddog.finance\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maddog-finance/security/maddog-finance-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Trading
- Finance
- Analytics
- Price-Action
---
