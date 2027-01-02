---
api_specs:
- filename: api-snap-browser-api-openapi.yml
  format: yaml
  label: API Snap Browser API
  slug: api-snap-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-snap/openapi/api-snap-browser-api-openapi.yml
- filename: api-snap-documents-api-openapi.yml
  format: yaml
  label: API Snap Documents API
  slug: api-snap-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-snap/openapi/api-snap-documents-api-openapi.yml
- filename: api-snap-images-api-openapi.yml
  format: yaml
  label: API Snap Images API
  slug: api-snap-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-snap/openapi/api-snap-images-api-openapi.yml
- filename: api-snap-security-api-openapi.yml
  format: yaml
  label: API Snap Security API
  slug: api-snap-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-snap/openapi/api-snap-security-api-openapi.yml
- filename: api-snap-utilities-api-openapi.yml
  format: yaml
  label: API Snap Utilities API
  slug: api-snap-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-snap/openapi/api-snap-utilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: api-snap.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 23:31:29 2027 GMT
  host: api-snap.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: API Snap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API Snap, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: API Snap
provider_slug: api-snap
slug: api-snap-domain-security
source_filename: api-snap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api-snap.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:31:29 2027 GMT\n  hsts: false\ndomains:\n- domain: api-snap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/api-snap/security/api-snap-domain-security.yml
summary_line: TLSv1.3
tags:
- API Utilities
- Developer Tools
- QR Codes
- Screenshots
- Image Processing
- PDF Generation
- Markdown
- URL Metadata
- Hashing
- JWT
- Base64
- UUID
- Color Conversion
- Lorem Ipsum
- Placeholder Images
---
