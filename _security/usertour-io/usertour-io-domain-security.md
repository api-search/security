---
api_specs:
- filename: usertour-io-analytics-api-openapi.yml
  format: yaml
  label: Usertour Analytics API
  slug: usertour-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-analytics-api-openapi.yml
- filename: usertour-io-attribute-definitions-api-openapi.yml
  format: yaml
  label: Usertour Attribute definitions API
  slug: usertour-io-attribute-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-attribute-definitions-api-openapi.yml
- filename: usertour-io-companies-api-openapi.yml
  format: yaml
  label: Usertour Companies API
  slug: usertour-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-companies-api-openapi.yml
- filename: usertour-io-content-api-openapi.yml
  format: yaml
  label: Usertour Content API
  slug: usertour-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-content-api-openapi.yml
- filename: usertour-io-content-versions-api-openapi.yml
  format: yaml
  label: Usertour Content versions API
  slug: usertour-io-content-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-content-versions-api-openapi.yml
- filename: usertour-io-environments-api-openapi.yml
  format: yaml
  label: Usertour Environments API
  slug: usertour-io-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-environments-api-openapi.yml
- filename: usertour-io-event-definitions-api-openapi.yml
  format: yaml
  label: Usertour Event definitions API
  slug: usertour-io-event-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-event-definitions-api-openapi.yml
- filename: usertour-io-events-api-openapi.yml
  format: yaml
  label: Usertour Events API
  slug: usertour-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-events-api-openapi.yml
- filename: usertour-io-localizations-api-openapi.yml
  format: yaml
  label: Usertour Localizations API
  slug: usertour-io-localizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-localizations-api-openapi.yml
- filename: usertour-io-me-api-openapi.yml
  format: yaml
  label: Usertour Me API
  slug: usertour-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-me-api-openapi.yml
- filename: usertour-io-segments-api-openapi.yml
  format: yaml
  label: Usertour Segments API
  slug: usertour-io-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-segments-api-openapi.yml
- filename: usertour-io-sessions-api-openapi.yml
  format: yaml
  label: Usertour Sessions API
  slug: usertour-io-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-sessions-api-openapi.yml
- filename: usertour-io-themes-api-openapi.yml
  format: yaml
  label: Usertour Themes API
  slug: usertour-io-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-themes-api-openapi.yml
- filename: usertour-io-users-api-openapi.yml
  format: yaml
  label: Usertour Users API
  slug: usertour-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-users-api-openapi.yml
- filename: usertour-io-webhooks-api-openapi.yml
  format: yaml
  label: Usertour Webhooks API
  slug: usertour-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertour-io/openapi/usertour-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usertour.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Feb 13 04:34:00 2027 GMT
  host: usertour.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 16:56:31 2027 GMT
  host: docs.usertour.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 04:34:00 2027 GMT
  host: api.usertour.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Usertour Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Usertour, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Usertour
provider_slug: usertour-io
slug: usertour-io-domain-security
source_filename: usertour-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usertour.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:34:00 2027 GMT\n  hsts: false\n- host: docs.usertour.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 16:56:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.usertour.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:34:00 2027 GMT\n  hsts: false\ndomains:\n- domain: usertour.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n \
  \ dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usertour-io/security/usertour-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Open Source
- User Onboarding
- Software-as-a-Service
- Developer Tools
---
