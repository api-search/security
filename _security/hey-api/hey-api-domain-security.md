---
api_specs:
- filename: hey-api-get-api-openapi.yml
  format: yaml
  label: Hey API Get API
  slug: hey-api-get-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hey-api/openapi/hey-api-get-api-openapi.yml
- filename: hey-api-hey-api-api-openapi.yml
  format: yaml
  label: Hey API Hey API
  slug: hey-api-hey-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hey-api/openapi/hey-api-hey-api-api-openapi.yml
- filename: hey-api-internal-api-openapi.yml
  format: yaml
  label: Hey API Internal API
  slug: hey-api-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hey-api/openapi/hey-api-internal-api-openapi.yml
- filename: hey-api-organizations-api-openapi.yml
  format: yaml
  label: Hey API Organizations API
  slug: hey-api-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hey-api/openapi/hey-api-organizations-api-openapi.yml
- filename: hey-api-specifications-api-openapi.yml
  format: yaml
  label: Hey API Specifications API
  slug: hey-api-specifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hey-api/openapi/hey-api-specifications-api-openapi.yml
- filename: hey-api-users-api-openapi.yml
  format: yaml
  label: Hey API Users API
  slug: hey-api-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hey-api/openapi/hey-api-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: heyapi.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 23:45:25 2027 GMT
  host: heyapi.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 11:31:05 2027 GMT
  host: api.heyapi.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hey API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hey API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hey API
provider_slug: hey-api
slug: hey-api-domain-security
source_filename: hey-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heyapi.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:45:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.heyapi.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 11:31:05 2027 GMT\n  hsts: false\ndomains:\n- domain: heyapi.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hey-api/security/hey-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Code Generation
- Developer Tools
- OpenAPI
- SDK
- TypeScript
- Python
- API Design
- Specification
- Registry
- Open Source
- SDK Generation
---
