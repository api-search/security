---
api_specs:
- filename: tradeverifyd-documents-api-openapi.yml
  format: yaml
  label: Tradeverifyd Documents API
  slug: tradeverifyd-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-documents-api-openapi.yml
- filename: tradeverifyd-entity-api-openapi.yml
  format: yaml
  label: Tradeverifyd Entity API
  slug: tradeverifyd-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-entity-api-openapi.yml
- filename: tradeverifyd-flags-api-openapi.yml
  format: yaml
  label: Tradeverifyd Flags API
  slug: tradeverifyd-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-flags-api-openapi.yml
- filename: tradeverifyd-organizations-api-openapi.yml
  format: yaml
  label: Tradeverifyd Organizations API
  slug: tradeverifyd-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-organizations-api-openapi.yml
- filename: tradeverifyd-relationships-api-openapi.yml
  format: yaml
  label: Tradeverifyd Relationships API
  slug: tradeverifyd-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-relationships-api-openapi.yml
- filename: tradeverifyd-reports-api-openapi.yml
  format: yaml
  label: Tradeverifyd Reports API
  slug: tradeverifyd-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-reports-api-openapi.yml
- filename: tradeverifyd-risk-events-api-openapi.yml
  format: yaml
  label: Tradeverifyd Risk Events API
  slug: tradeverifyd-risk-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-risk-events-api-openapi.yml
- filename: tradeverifyd-scitt-reference-apis-api-openapi.yml
  format: yaml
  label: Tradeverifyd SCITT Reference APIs API
  slug: tradeverifyd-scitt-reference-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-scitt-reference-apis-api-openapi.yml
- filename: tradeverifyd-shipments-api-openapi.yml
  format: yaml
  label: Tradeverifyd Shipments API
  slug: tradeverifyd-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-shipments-api-openapi.yml
- filename: tradeverifyd-system-api-openapi.yml
  format: yaml
  label: Tradeverifyd System API
  slug: tradeverifyd-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-system-api-openapi.yml
- filename: tradeverifyd-transparency-log-api-openapi.yml
  format: yaml
  label: Tradeverifyd Transparency Log API
  slug: tradeverifyd-transparency-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-transparency-log-api-openapi.yml
- filename: tradeverifyd-us-customs-api-openapi.yml
  format: yaml
  label: Tradeverifyd US Customs API
  slug: tradeverifyd-us-customs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-us-customs-api-openapi.yml
- filename: tradeverifyd-verifiable-credentials-api-openapi.yml
  format: yaml
  label: Tradeverifyd Verifiable Credentials API
  slug: tradeverifyd-verifiable-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeverifyd/openapi/tradeverifyd-verifiable-credentials-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tradeverifyd.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 16 07:50:06 2027 GMT
  host: tradeverifyd.com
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
- host: api.tradeverifyd.com
  https: false
  https_record:
    present: false
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tradeverifyd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tradeverifyd, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tradeverifyd
provider_slug: tradeverifyd
slug: tradeverifyd-domain-security
source_filename: tradeverifyd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradeverifyd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 07:50:06 2027 GMT\n  hsts: null\n- host: api.tradeverifyd.com\n  https_record:\n    present: false\n  https: false\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tradeverifyd.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradeverifyd/security/tradeverifyd-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Supply Chain
- Trade Compliance
- Risk Management
- Verifiable Credentials
- Customs
- Entity Resolution
- Logistics
---
