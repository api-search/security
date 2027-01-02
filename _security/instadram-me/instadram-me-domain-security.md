---
api_specs:
- filename: instadram-me-activity-api-openapi.yml
  format: yaml
  label: Instadram Activity API
  slug: instadram-me-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instadram-me/openapi/instadram-me-activity-api-openapi.yml
- filename: instadram-me-bottles-api-openapi.yml
  format: yaml
  label: Instadram Bottles API
  slug: instadram-me-bottles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instadram-me/openapi/instadram-me-bottles-api-openapi.yml
- filename: instadram-me-cocktails-api-openapi.yml
  format: yaml
  label: Instadram Cocktails API
  slug: instadram-me-cocktails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instadram-me/openapi/instadram-me-cocktails-api-openapi.yml
- filename: instadram-me-collections-api-openapi.yml
  format: yaml
  label: Instadram Collections API
  slug: instadram-me-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instadram-me/openapi/instadram-me-collections-api-openapi.yml
- filename: instadram-me-expressions-api-openapi.yml
  format: yaml
  label: Instadram Expressions API
  slug: instadram-me-expressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instadram-me/openapi/instadram-me-expressions-api-openapi.yml
- filename: instadram-me-search-api-openapi.yml
  format: yaml
  label: Instadram Search API
  slug: instadram-me-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instadram-me/openapi/instadram-me-search-api-openapi.yml
- filename: instadram-me-users-api-openapi.yml
  format: yaml
  label: Instadram Users API
  slug: instadram-me-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instadram-me/openapi/instadram-me-users-api-openapi.yml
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
  domain: instadram.me
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: web.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 03:53:40 2027 GMT
  host: instadram.me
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
- cert_expires: Mar 11 17:59:14 2027 GMT
  host: api.instadram.me
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 22:53:04 2027 GMT
  host: api-instadram-me.web.app
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Instadram Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Instadram, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Instadram
provider_slug: instadram-me
slug: instadram-me-domain-security
source_filename: instadram-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: instadram.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:53:40 2027 GMT\n  hsts: false\n- host: api.instadram.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 17:59:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api-instadram-me.web.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 22:53:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: instadram.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: web.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instadram-me/security/instadram-me-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Whiskey inventory
- Bottle scanner
- Tasting journal
---
