---
api_specs:
- filename: authzed-experimental-api-openapi.yml
  format: yaml
  label: Authzed Experimental API
  slug: authzed-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/authzed/openapi/authzed-experimental-api-openapi.yml
- filename: authzed-permissions-api-openapi.yml
  format: yaml
  label: Authzed Permissions API
  slug: authzed-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/authzed/openapi/authzed-permissions-api-openapi.yml
- filename: authzed-relationships-api-openapi.yml
  format: yaml
  label: Authzed Relationships API
  slug: authzed-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/authzed/openapi/authzed-relationships-api-openapi.yml
- filename: authzed-schema-api-openapi.yml
  format: yaml
  label: Authzed Schema API
  slug: authzed-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/authzed/openapi/authzed-schema-api-openapi.yml
- filename: authzed-watch-api-openapi.yml
  format: yaml
  label: Authzed Watch API
  slug: authzed-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/authzed/openapi/authzed-watch-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: authzed.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  1 14:33:28 2027 GMT
  host: authzed.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 18:30:00 2027 GMT
  host: app.authzed.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 15:46:03 2027 GMT
  host: grpc.authzed.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Authzed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Authzed, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Authzed
provider_slug: authzed
slug: authzed-domain-security
source_filename: authzed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: authzed.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:33:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.authzed.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:30:00 2027 GMT\n  hsts: null\n- host: grpc.authzed.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 15:46:03 2027 GMT\n  hsts: null\ndomains:\n- domain: authzed.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/authzed/security/authzed-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authorization
- Access Control
- Permissions
- Zanzibar
- SpiceDB
- gRPC
- REST
- Relationship-Based Access Control
- ReBAC
- Fine-Grained Authorization
- Identity
- Security
---
