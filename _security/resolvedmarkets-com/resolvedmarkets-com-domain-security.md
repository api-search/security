---
api_specs:
- filename: resolvedmarkets-com-account-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Account API
  slug: resolvedmarkets-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-account-api-openapi.yml
- filename: resolvedmarkets-com-admin-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Admin API
  slug: resolvedmarkets-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-admin-api-openapi.yml
- filename: resolvedmarkets-com-backtest-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Backtest API
  slug: resolvedmarkets-com-backtest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-backtest-api-openapi.yml
- filename: resolvedmarkets-com-exchange-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Exchange API
  slug: resolvedmarkets-com-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-exchange-api-openapi.yml
- filename: resolvedmarkets-com-markets-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Markets API
  slug: resolvedmarkets-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-markets-api-openapi.yml
- filename: resolvedmarkets-com-payments-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Payments API
  slug: resolvedmarkets-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-payments-api-openapi.yml
- filename: resolvedmarkets-com-public-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Public API
  slug: resolvedmarkets-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-public-api-openapi.yml
- filename: resolvedmarkets-com-snapshots-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Snapshots API
  slug: resolvedmarkets-com-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-snapshots-api-openapi.yml
- filename: resolvedmarkets-com-strategies-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Strategies API
  slug: resolvedmarkets-com-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-strategies-api-openapi.yml
- filename: resolvedmarkets-com-system-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com System API
  slug: resolvedmarkets-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-system-api-openapi.yml
- filename: resolvedmarkets-com-trades-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Trades API
  slug: resolvedmarkets-com-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-trades-api-openapi.yml
- filename: resolvedmarkets-com-wallets-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Wallets API
  slug: resolvedmarkets-com-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-wallets-api-openapi.yml
- filename: resolvedmarkets-com-webhooks-api-openapi.yml
  format: yaml
  label: resolvedmarkets-com Webhooks API
  slug: resolvedmarkets-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvedmarkets-com/openapi/resolvedmarkets-com-webhooks-api-openapi.yml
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
  domain: resolvedmarkets.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 19 19:19:07 2027 GMT
  host: resolvedmarkets.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 19 19:19:07 2027 GMT
  host: api.resolvedmarkets.com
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
name: resolvedmarkets-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for resolvedmarkets-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: resolvedmarkets-com
provider_slug: resolvedmarkets-com
slug: resolvedmarkets-com-domain-security
source_filename: resolvedmarkets-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: resolvedmarkets.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 19:19:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.resolvedmarkets.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 19:19:07 2027 GMT\n  hsts: null\ndomains:\n- domain: resolvedmarkets.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/resolvedmarkets-com/security/resolvedmarkets-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Finance
- Prediction Markets
- Backtesting
---
