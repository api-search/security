---
api_specs:
- filename: answerline-dev-async-api-openapi.yml
  format: yaml
  label: answerline-dev Async API
  slug: answerline-dev-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerline-dev/openapi/answerline-dev-async-api-openapi.yml
- filename: answerline-dev-countries-api-openapi.yml
  format: yaml
  label: answerline-dev Countries API
  slug: answerline-dev-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerline-dev/openapi/answerline-dev-countries-api-openapi.yml
- filename: answerline-dev-credits-api-openapi.yml
  format: yaml
  label: answerline-dev Credits API
  slug: answerline-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerline-dev/openapi/answerline-dev-credits-api-openapi.yml
- filename: answerline-dev-monitor-api-openapi.yml
  format: yaml
  label: answerline-dev Monitor API
  slug: answerline-dev-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerline-dev/openapi/answerline-dev-monitor-api-openapi.yml
- filename: answerline-dev-states-api-openapi.yml
  format: yaml
  label: answerline-dev States API
  slug: answerline-dev-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerline-dev/openapi/answerline-dev-states-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:admin@answerline.dev"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: answerline.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 23:12:40 2027 GMT
  host: answerline.dev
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
- cert_expires: Feb 13 06:47:17 2027 GMT
  host: api.answerline.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: answerline-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for answerline-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: answerline-dev
provider_slug: answerline-dev
slug: answerline-dev-domain-security
source_filename: answerline-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: answerline.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:12:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.answerline.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:47:17 2027 GMT\n  hsts: null\ndomains:\n- domain: answerline.dev\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:admin@answerline.dev\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/answerline-dev/security/answerline-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Visibility
- Marketing
- Analytics
---
