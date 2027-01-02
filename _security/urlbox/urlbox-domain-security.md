---
api_specs:
- filename: urlbox-render-api-openapi.yml
  format: yaml
  label: Urlbox Render API
  slug: urlbox-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urlbox/openapi/urlbox-render-api-openapi.yml
- filename: urlbox-render-links-api-openapi.yml
  format: yaml
  label: Urlbox Render Links API
  slug: urlbox-render-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urlbox/openapi/urlbox-render-links-api-openapi.yml
- filename: urlbox-status-api-openapi.yml
  format: yaml
  label: Urlbox Status API
  slug: urlbox-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urlbox/openapi/urlbox-status-api-openapi.yml
- filename: urlbox-usage-api-openapi.yml
  format: yaml
  label: Urlbox Usage API
  slug: urlbox-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urlbox/openapi/urlbox-usage-api-openapi.yml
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
  domain: urlbox.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Mar  5 00:10:40 2027 GMT
  host: urlbox.com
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
- cert_expires: Mar  3 12:02:59 2027 GMT
  host: api.urlbox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Urlbox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Urlbox, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Urlbox
provider_slug: urlbox
slug: urlbox-domain-security
source_filename: urlbox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: urlbox.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:10:40 2027 GMT\n  hsts: false\n- host: api.urlbox.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:02:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: urlbox.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/urlbox/security/urlbox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Screenshots
- Rendering
- PDF
- Video
- Web Capture
---
