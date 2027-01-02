---
api_specs:
- filename: logspot-io-actions-api-openapi.yml
  format: yaml
  label: Leapio Actions API
  slug: logspot-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-actions-api-openapi.yml
- filename: logspot-io-analytics-api-openapi.yml
  format: yaml
  label: Leapio Analytics API
  slug: logspot-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-analytics-api-openapi.yml
- filename: logspot-io-companies-api-openapi.yml
  format: yaml
  label: Leapio Companies API
  slug: logspot-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-companies-api-openapi.yml
- filename: logspot-io-consent-api-openapi.yml
  format: yaml
  label: Leapio Consent API
  slug: logspot-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-consent-api-openapi.yml
- filename: logspot-io-events-api-openapi.yml
  format: yaml
  label: Leapio Events API
  slug: logspot-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-events-api-openapi.yml
- filename: logspot-io-groups-api-openapi.yml
  format: yaml
  label: Leapio Groups API
  slug: logspot-io-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-groups-api-openapi.yml
- filename: logspot-io-identities-api-openapi.yml
  format: yaml
  label: Leapio Identities API
  slug: logspot-io-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-identities-api-openapi.yml
- filename: logspot-io-identity-api-openapi.yml
  format: yaml
  label: Leapio Identity API
  slug: logspot-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-identity-api-openapi.yml
- filename: logspot-io-organization-api-openapi.yml
  format: yaml
  label: Leapio Organization API
  slug: logspot-io-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-organization-api-openapi.yml
- filename: logspot-io-privacy-requests-api-openapi.yml
  format: yaml
  label: Leapio Privacy Requests API
  slug: logspot-io-privacy-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-privacy-requests-api-openapi.yml
- filename: logspot-io-revenue-api-openapi.yml
  format: yaml
  label: Leapio Revenue API
  slug: logspot-io-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-revenue-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: logspot.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 22:02:14 2027 GMT
  host: logspot.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Leapio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Leapio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Leapio
provider_slug: logspot-io
slug: logspot-io-domain-security
source_filename: logspot-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: logspot.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:02:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: logspot.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/logspot-io/security/logspot-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Analytics
- Product Analytics
- Go-To-Market
- Identity Resolution
- Revenue Attribution
- MCP
- Consent
---
