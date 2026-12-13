---
api_specs:
- filename: regtail-com-account-api-openapi.yml
  format: yaml
  label: RegTail Account API
  slug: regtail-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regtail-com/openapi/regtail-com-account-api-openapi.yml
- filename: regtail-com-checks-api-openapi.yml
  format: yaml
  label: RegTail Checks API
  slug: regtail-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regtail-com/openapi/regtail-com-checks-api-openapi.yml
- filename: regtail-com-mot-index-api-openapi.yml
  format: yaml
  label: RegTail MOT Index API
  slug: regtail-com-mot-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regtail-com/openapi/regtail-com-mot-index-api-openapi.yml
- filename: regtail-com-sandbox-api-openapi.yml
  format: yaml
  label: RegTail Sandbox API
  slug: regtail-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regtail-com/openapi/regtail-com-sandbox-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: regtail.com
  spf: false
hosts:
- cert_expires: Jan  1 20:35:34 2027 GMT
  host: regtail.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RegTail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RegTail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: RegTail
provider_slug: regtail-com
slug: regtail-com-domain-security
source_filename: regtail-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: regtail.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 20:35:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: regtail.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/regtail-com/security/regtail-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- MOT
- Used Car History
- Vehicle Checks
---
