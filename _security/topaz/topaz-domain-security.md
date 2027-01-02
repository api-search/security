---
api_specs:
- filename: topaz-authorizer-api-openapi.yml
  format: yaml
  label: Topaz Authorizer API
  slug: topaz-authorizer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topaz/openapi/topaz-authorizer-api-openapi.yml
- filename: topaz-directory-checks-api-openapi.yml
  format: yaml
  label: Topaz Directory Checks API
  slug: topaz-directory-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topaz/openapi/topaz-directory-checks-api-openapi.yml
- filename: topaz-directory-objects-api-openapi.yml
  format: yaml
  label: Topaz Directory Objects API
  slug: topaz-directory-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topaz/openapi/topaz-directory-objects-api-openapi.yml
- filename: topaz-directory-relations-api-openapi.yml
  format: yaml
  label: Topaz Directory Relations API
  slug: topaz-directory-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topaz/openapi/topaz-directory-relations-api-openapi.yml
- filename: topaz-policies-api-openapi.yml
  format: yaml
  label: Topaz Policies API
  slug: topaz-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topaz/openapi/topaz-policies-api-openapi.yml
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
  domain: topaz.sh
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: aserto.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 13:27:14 2027 GMT
  host: www.topaz.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: authorizer.prod.aserto.com
  https: false
  https_record:
    present: false
- host: directory.prod.aserto.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Topaz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Topaz, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Topaz
provider_slug: topaz
slug: topaz-domain-security
source_filename: topaz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.topaz.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 13:27:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: authorizer.prod.aserto.com\n  https_record:\n    present: false\n  https: false\n- host: directory.prod.aserto.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: topaz.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: aserto.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/topaz/security/topaz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Access Control
- Authorization
- Fine-Grained Authorization
- Open Source
- RBAC
- ReBAC
- Zanzibar
- OPA
- Policy as Code
---
