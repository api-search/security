---
api_specs:
- filename: rivalsweeper-com-account-api-openapi.yml
  format: yaml
  label: RivalSweeper Account API
  slug: rivalsweeper-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-account-api-openapi.yml
- filename: rivalsweeper-com-coverage-api-openapi.yml
  format: yaml
  label: RivalSweeper Coverage API
  slug: rivalsweeper-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-coverage-api-openapi.yml
- filename: rivalsweeper-com-data-request-api-openapi.yml
  format: yaml
  label: RivalSweeper Data Request API
  slug: rivalsweeper-com-data-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-data-request-api-openapi.yml
- filename: rivalsweeper-com-monitoring-api-openapi.yml
  format: yaml
  label: RivalSweeper Monitoring API
  slug: rivalsweeper-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-monitoring-api-openapi.yml
- filename: rivalsweeper-com-signals-api-openapi.yml
  format: yaml
  label: RivalSweeper Signals API
  slug: rivalsweeper-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivalsweeper-com/openapi/rivalsweeper-com-signals-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: www.rivalsweeper.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: rivalsweeper.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 19:10:21 2027 GMT
  host: rivalsweeper.com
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
- cert_expires: Feb 25 19:10:21 2027 GMT
  host: mcp.rivalsweeper.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RivalSweeper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RivalSweeper, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: RivalSweeper
provider_slug: rivalsweeper-com
slug: rivalsweeper-com-domain-security
source_filename: rivalsweeper-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rivalsweeper.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:10:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.rivalsweeper.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:10:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rivalsweeper.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.rivalsweeper.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/rivalsweeper-com/security/rivalsweeper-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- E-Commerce
- Competitive Intelligence
- Artificial Intelligence
- Pricing
- Monitoring
---
