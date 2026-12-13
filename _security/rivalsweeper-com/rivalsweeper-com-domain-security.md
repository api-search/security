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
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:nir@rivalsweeper.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-23'
    index:
    - alpn:
      - h2
      - h3
      target: www.rivalsweeper.com
    published: true
  dnssec: true
  domain: rivalsweeper.com
  spf: true
hosts:
- cert_expires: Dec 28 18:33:43 2026 GMT
  host: rivalsweeper.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RivalSweeper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RivalSweeper, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: RivalSweeper
provider_slug: rivalsweeper-com
slug: rivalsweeper-com-domain-security
source_filename: rivalsweeper-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rivalsweeper.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 18:33:43 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rivalsweeper.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:nir@rivalsweeper.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: true\n    index:\n    - target: www.rivalsweeper.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/rivalsweeper-com/security/rivalsweeper-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- E-Commerce
- Competitive Intelligence
- Artificial Intelligence
- Pricing
- Monitoring
---
