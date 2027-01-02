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
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: regtail.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 18:31:54 2027 GMT
  host: regtail.com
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
name: RegTail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RegTail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: RegTail
provider_slug: regtail-com
slug: regtail-com-domain-security
source_filename: regtail-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: regtail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 18:31:54 2027 GMT\n  hsts: false\ndomains:\n- domain: regtail.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/regtail-com/security/regtail-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- MOT
- Used Car History
- Vehicle Checks
---
