---
api_specs:
- filename: courtdelta-com-attorney-cta-api-openapi.yml
  format: yaml
  label: Court Delta Attorney Cta API
  slug: courtdelta-com-attorney-cta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-attorney-cta-api-openapi.yml
- filename: courtdelta-com-calendar-api-openapi.yml
  format: yaml
  label: Court Delta Calendar API
  slug: courtdelta-com-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-calendar-api-openapi.yml
- filename: courtdelta-com-case-lookup-public-api-openapi.yml
  format: yaml
  label: Court Delta Case Lookup Public API
  slug: courtdelta-com-case-lookup-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-case-lookup-public-api-openapi.yml
- filename: courtdelta-com-case-summary-api-openapi.yml
  format: yaml
  label: Court Delta Case Summary API
  slug: courtdelta-com-case-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-case-summary-api-openapi.yml
- filename: courtdelta-com-citation-check-api-openapi.yml
  format: yaml
  label: Court Delta Citation Check API
  slug: courtdelta-com-citation-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-citation-check-api-openapi.yml
- filename: courtdelta-com-court-date-lookup-api-openapi.yml
  format: yaml
  label: Court Delta Court Date Lookup API
  slug: courtdelta-com-court-date-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-court-date-lookup-api-openapi.yml
- filename: courtdelta-com-courthouse-info-api-openapi.yml
  format: yaml
  label: Court Delta Courthouse Info API
  slug: courtdelta-com-courthouse-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-courthouse-info-api-openapi.yml
- filename: courtdelta-com-expunction-options-api-openapi.yml
  format: yaml
  label: Court Delta Expunction Options API
  slug: courtdelta-com-expunction-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-expunction-options-api-openapi.yml
- filename: courtdelta-com-license-points-api-openapi.yml
  format: yaml
  label: Court Delta License Points API
  slug: courtdelta-com-license-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-license-points-api-openapi.yml
- filename: courtdelta-com-public-api-openapi.yml
  format: yaml
  label: Court Delta Public API
  slug: courtdelta-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-public-api-openapi.yml
- filename: courtdelta-com-settings-api-openapi.yml
  format: yaml
  label: Court Delta Settings API
  slug: courtdelta-com-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-settings-api-openapi.yml
- filename: courtdelta-com-subscribe-api-openapi.yml
  format: yaml
  label: Court Delta Subscribe API
  slug: courtdelta-com-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/courtdelta-com/openapi/courtdelta-com-subscribe-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: courtdelta.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 21:31:36 2027 GMT
  host: courtdelta.com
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
- cert_expires: Jan 22 19:04:56 2027 GMT
  host: app.courtdelta.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 08:06:29 2027 GMT
  host: mcp.courtdelta.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Court Delta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Court Delta, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Court Delta
provider_slug: courtdelta-com
slug: courtdelta-com-domain-security
source_filename: courtdelta-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: courtdelta.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:31:36 2027 GMT\n  hsts: false\n- host: app.courtdelta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 19:04:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.courtdelta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 08:06:29 2027 GMT\n  hsts: false\ndomains:\n- domain: courtdelta.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/courtdelta-com/security/courtdelta-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Legal
- Court Records
- Case Tracking
- Notification
- North Carolina
- MCP
---
