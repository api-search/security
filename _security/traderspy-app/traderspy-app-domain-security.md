---
api_specs:
- filename: traderspy-app-ai-signals-api-openapi.yml
  format: yaml
  label: TraderSpy AI signals API
  slug: traderspy-app-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-ai-signals-api-openapi.yml
- filename: traderspy-app-analysis-api-openapi.yml
  format: yaml
  label: TraderSpy Analysis API
  slug: traderspy-app-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-analysis-api-openapi.yml
- filename: traderspy-app-market-data-api-openapi.yml
  format: yaml
  label: TraderSpy Market data API
  slug: traderspy-app-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-market-data-api-openapi.yml
- filename: traderspy-app-smart-money-api-openapi.yml
  format: yaml
  label: TraderSpy Smart money API
  slug: traderspy-app-smart-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-smart-money-api-openapi.yml
- filename: traderspy-app-your-strategies-api-openapi.yml
  format: yaml
  label: TraderSpy Your strategies API
  slug: traderspy-app-your-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-your-strategies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: traderspy.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb  4 19:32:05 2027 GMT
  host: traderspy.app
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
- cert_expires: Feb 15 12:24:55 2027 GMT
  host: api.traderspy.app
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TraderSpy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TraderSpy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: TraderSpy
provider_slug: traderspy-app
slug: traderspy-app-domain-security
source_filename: traderspy-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: traderspy.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 19:32:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.traderspy.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 12:24:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: traderspy.app\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf:\
  \ true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traderspy-app/security/traderspy-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Cryptocurrency
- Analytics
- Market Data
---
