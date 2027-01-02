---
api_specs:
- filename: vulk-dev-models-api-openapi.yml
  format: yaml
  label: vulk-dev Models API
  slug: vulk-dev-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulk-dev/openapi/vulk-dev-models-api-openapi.yml
- filename: vulk-dev-operations-api-openapi.yml
  format: yaml
  label: vulk-dev Operations API
  slug: vulk-dev-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulk-dev/openapi/vulk-dev-operations-api-openapi.yml
- filename: vulk-dev-pay-as-you-go-previous-vulk-api-openapi.yml
  format: yaml
  label: vulk-dev Pay-as-you-go (previous VULK) API
  slug: vulk-dev-pay-as-you-go-previous-vulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulk-dev/openapi/vulk-dev-pay-as-you-go-previous-vulk-api-openapi.yml
- filename: vulk-dev-projects-api-openapi.yml
  format: yaml
  label: vulk-dev Projects API
  slug: vulk-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulk-dev/openapi/vulk-dev-projects-api-openapi.yml
- filename: vulk-dev-usage-api-openapi.yml
  format: yaml
  label: vulk-dev Usage API
  slug: vulk-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulk-dev/openapi/vulk-dev-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vulk.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  9 16:17:55 2027 GMT
  host: vulk.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 13:44:32 2027 GMT
  host: support.vulk.dev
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
- cert_expires: Feb  5 13:44:32 2027 GMT
  host: app.vulk.dev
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
name: vulk-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for vulk-dev, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: vulk-dev
provider_slug: vulk-dev
slug: vulk-dev-domain-security
source_filename: vulk-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vulk.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 16:17:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: support.vulk.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 13:44:32 2027 GMT\n  hsts: false\n- host: app.vulk.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 13:44:32 2027 GMT\n  hsts: false\ndomains:\n- domain: vulk.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\
  \n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vulk-dev/security/vulk-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- App Builder
- No-Code
- 3D
---
