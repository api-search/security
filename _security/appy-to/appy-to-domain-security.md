---
api_specs:
- filename: appy-to-account-api-openapi.yml
  format: yaml
  label: Appy Account API
  slug: appy-to-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-account-api-openapi.yml
- filename: appy-to-api-keys-api-openapi.yml
  format: yaml
  label: Appy API keys API
  slug: appy-to-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-api-keys-api-openapi.yml
- filename: appy-to-apps-api-openapi.yml
  format: yaml
  label: Appy Apps API
  slug: appy-to-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-apps-api-openapi.yml
- filename: appy-to-attribution-api-openapi.yml
  format: yaml
  label: Appy Attribution API
  slug: appy-to-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-attribution-api-openapi.yml
- filename: appy-to-client-api-api-openapi.yml
  format: yaml
  label: Appy Client API
  slug: appy-to-client-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-client-api-api-openapi.yml
- filename: appy-to-domains-api-openapi.yml
  format: yaml
  label: Appy Domains API
  slug: appy-to-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-domains-api-openapi.yml
- filename: appy-to-links-api-openapi.yml
  format: yaml
  label: Appy Links API
  slug: appy-to-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-links-api-openapi.yml
- filename: appy-to-postbacks-api-openapi.yml
  format: yaml
  label: Appy Postbacks API
  slug: appy-to-postbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-postbacks-api-openapi.yml
- filename: appy-to-statistics-api-openapi.yml
  format: yaml
  label: Appy Statistics API
  slug: appy-to-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-statistics-api-openapi.yml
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
  domain: appy.to
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 17:53:07 2027 GMT
  host: appy.to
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
- cert_expires: Jan 19 17:53:07 2027 GMT
  host: api.appy.to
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
name: Appy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Appy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Appy
provider_slug: appy-to
slug: appy-to-domain-security
source_filename: appy-to-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appy.to\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 17:53:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.appy.to\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 17:53:07 2027 GMT\n  hsts: null\ndomains:\n- domain: appy.to\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appy-to/security/appy-to-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Deep Links
- Smart Links
- QR Codes
- Marketing
- Analytics
---
