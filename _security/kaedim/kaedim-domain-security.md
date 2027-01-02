---
api_specs:
- filename: kaedim-assets-api-openapi.yml
  format: yaml
  label: Kaedim Assets API
  slug: kaedim-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaedim/openapi/kaedim-assets-api-openapi.yml
- filename: kaedim-auth-api-openapi.yml
  format: yaml
  label: Kaedim Auth API
  slug: kaedim-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaedim/openapi/kaedim-auth-api-openapi.yml
- filename: kaedim-generation-api-openapi.yml
  format: yaml
  label: Kaedim Generation API
  slug: kaedim-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaedim/openapi/kaedim-generation-api-openapi.yml
- filename: kaedim-webhooks-api-openapi.yml
  format: yaml
  label: Kaedim Webhooks API
  slug: kaedim-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaedim/openapi/kaedim-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kaedim3d.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 00:35:46 2027 GMT
  host: www.kaedim3d.com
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
- cert_expires: Feb 28 09:30:14 2027 GMT
  host: docs.kaedim3d.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 12:59:30 2027 GMT
  host: api.kaedim3d.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kaedim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kaedim, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kaedim
provider_slug: kaedim
slug: kaedim-domain-security
source_filename: kaedim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kaedim3d.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 00:35:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.kaedim3d.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 09:30:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.kaedim3d.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:59:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kaedim3d.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog;\
  \ cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaedim/security/kaedim-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- 3D
- Artificial Intelligence
- Generative AI
- Gaming
- 3D Models
- Asset Generation
- Content Generation
- Machine Learning
---
