---
api_specs:
- filename: sentistream-dev-account-api-openapi.yml
  format: yaml
  label: SentiStream Account API
  slug: sentistream-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-account-api-openapi.yml
- filename: sentistream-dev-analyze-api-openapi.yml
  format: yaml
  label: SentiStream Analyze API
  slug: sentistream-dev-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-analyze-api-openapi.yml
- filename: sentistream-dev-collections-and-alerts-api-openapi.yml
  format: yaml
  label: SentiStream Collections and alerts API
  slug: sentistream-dev-collections-and-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-collections-and-alerts-api-openapi.yml
- filename: sentistream-dev-coverage-and-status-api-openapi.yml
  format: yaml
  label: SentiStream Coverage and status API
  slug: sentistream-dev-coverage-and-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-coverage-and-status-api-openapi.yml
- filename: sentistream-dev-insiders-api-openapi.yml
  format: yaml
  label: SentiStream Insiders API
  slug: sentistream-dev-insiders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-insiders-api-openapi.yml
- filename: sentistream-dev-market-api-openapi.yml
  format: yaml
  label: SentiStream Market API
  slug: sentistream-dev-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-market-api-openapi.yml
- filename: sentistream-dev-news-api-openapi.yml
  format: yaml
  label: SentiStream News API
  slug: sentistream-dev-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-news-api-openapi.yml
- filename: sentistream-dev-polymarket-api-openapi.yml
  format: yaml
  label: SentiStream Polymarket API
  slug: sentistream-dev-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-polymarket-api-openapi.yml
- filename: sentistream-dev-social-api-openapi.yml
  format: yaml
  label: SentiStream Social API
  slug: sentistream-dev-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-social-api-openapi.yml
- filename: sentistream-dev-stream-api-openapi.yml
  format: yaml
  label: SentiStream Stream API
  slug: sentistream-dev-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-stream-api-openapi.yml
- filename: sentistream-dev-tickers-api-openapi.yml
  format: yaml
  label: SentiStream Tickers API
  slug: sentistream-dev-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-tickers-api-openapi.yml
- filename: sentistream-dev-trending-api-openapi.yml
  format: yaml
  label: SentiStream Trending API
  slug: sentistream-dev-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-trending-api-openapi.yml
- filename: sentistream-dev-webhooks-api-openapi.yml
  format: yaml
  label: SentiStream Webhooks API
  slug: sentistream-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentistream-dev/openapi/sentistream-dev-webhooks-api-openapi.yml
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
  domain: sentistream.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 09:21:51 2027 GMT
  host: sentistream.dev
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Mar  7 08:58:54 2027 GMT
  host: api.sentistream.dev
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
name: SentiStream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SentiStream, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SentiStream
provider_slug: sentistream-dev
slug: sentistream-dev-domain-security
source_filename: sentistream-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sentistream.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:21:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.sentistream.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:58:54 2027 GMT\n  hsts: null\ndomains:\n- domain: sentistream.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sentistream-dev/security/sentistream-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sentiment
- Finance
- Data
---
