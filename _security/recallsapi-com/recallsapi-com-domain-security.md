---
api_specs:
- filename: recallsapi-com-account-api-openapi.yml
  format: yaml
  label: recallsapi-com Account API
  slug: recallsapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-account-api-openapi.yml
- filename: recallsapi-com-alerts-api-openapi.yml
  format: yaml
  label: recallsapi-com Alerts API
  slug: recallsapi-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-alerts-api-openapi.yml
- filename: recallsapi-com-billing-api-openapi.yml
  format: yaml
  label: recallsapi-com Billing API
  slug: recallsapi-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-billing-api-openapi.yml
- filename: recallsapi-com-catalogs-api-openapi.yml
  format: yaml
  label: recallsapi-com Catalogs API
  slug: recallsapi-com-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-catalogs-api-openapi.yml
- filename: recallsapi-com-check-api-openapi.yml
  format: yaml
  label: recallsapi-com Check API
  slug: recallsapi-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-check-api-openapi.yml
- filename: recallsapi-com-credits-api-openapi.yml
  format: yaml
  label: recallsapi-com Credits API
  slug: recallsapi-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-credits-api-openapi.yml
- filename: recallsapi-com-health-api-openapi.yml
  format: yaml
  label: recallsapi-com Health API
  slug: recallsapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-health-api-openapi.yml
- filename: recallsapi-com-keys-api-openapi.yml
  format: yaml
  label: recallsapi-com Keys API
  slug: recallsapi-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-keys-api-openapi.yml
- filename: recallsapi-com-mcp-api-openapi.yml
  format: yaml
  label: recallsapi-com MCP API
  slug: recallsapi-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-mcp-api-openapi.yml
- filename: recallsapi-com-recalls-api-openapi.yml
  format: yaml
  label: recallsapi-com Recalls API
  slug: recallsapi-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-recalls-api-openapi.yml
- filename: recallsapi-com-receipts-api-openapi.yml
  format: yaml
  label: recallsapi-com Receipts API
  slug: recallsapi-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-receipts-api-openapi.yml
- filename: recallsapi-com-signals-api-openapi.yml
  format: yaml
  label: recallsapi-com Signals API
  slug: recallsapi-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-signals-api-openapi.yml
- filename: recallsapi-com-vehicles-api-openapi.yml
  format: yaml
  label: recallsapi-com Vehicles API
  slug: recallsapi-com-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-vehicles-api-openapi.yml
- filename: recallsapi-com-well-known-api-openapi.yml
  format: yaml
  label: recallsapi-com .well Known API
  slug: recallsapi-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallsapi-com/openapi/recallsapi-com-well-known-api-openapi.yml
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
  domain: recallsapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 14:32:06 2027 GMT
  host: recallsapi.com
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
- cert_expires: Mar  4 14:30:36 2027 GMT
  host: api.recallsapi.com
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
name: recallsapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for recallsapi-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: recallsapi-com
provider_slug: recallsapi-com
slug: recallsapi-com-domain-security
source_filename: recallsapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recallsapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 14:32:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.recallsapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 14:30:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: recallsapi.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recallsapi-com/security/recallsapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Recall
- E-Commerce
- Safety
- US-Agencies
---
