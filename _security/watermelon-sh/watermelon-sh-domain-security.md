---
api_specs:
- filename: watermelon-sh-catalog-api-openapi.yml
  format: yaml
  label: Watermelon Catalog API
  slug: watermelon-sh-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watermelon-sh/openapi/watermelon-sh-catalog-api-openapi.yml
- filename: watermelon-sh-docs-api-openapi.yml
  format: yaml
  label: Watermelon Docs API
  slug: watermelon-sh-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watermelon-sh/openapi/watermelon-sh-docs-api-openapi.yml
- filename: watermelon-sh-products-api-openapi.yml
  format: yaml
  label: Watermelon Products API
  slug: watermelon-sh-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watermelon-sh/openapi/watermelon-sh-products-api-openapi.yml
- filename: watermelon-sh-studio-api-openapi.yml
  format: yaml
  label: Watermelon Studio API
  slug: watermelon-sh-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watermelon-sh/openapi/watermelon-sh-studio-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: watermelon.sh
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 00:53:19 2027 GMT
  host: watermelon.sh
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
- cert_expires: Feb 25 09:09:40 2027 GMT
  host: studio.watermelon.sh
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
- cert_expires: Feb 20 17:45:18 2027 GMT
  host: ui.watermelon.sh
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Watermelon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Watermelon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Watermelon
provider_slug: watermelon-sh
slug: watermelon-sh-domain-security
source_filename: watermelon-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: watermelon.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 00:53:19 2027 GMT\n  hsts: false\n- host: studio.watermelon.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 09:09:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ui.watermelon.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 17:45:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: watermelon.sh\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\
  \n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/watermelon-sh/security/watermelon-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Design
- Startups
- UI
- Component Library
- Artificial Intelligence
---
