---
api_specs:
- filename: scope-online-action-api-openapi.yml
  format: yaml
  label: Scope Action API
  slug: scope-online-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scope-online/openapi/scope-online-action-api-openapi.yml
- filename: scope-online-openapi-json-api-openapi.yml
  format: yaml
  label: Scope Openapi.json API
  slug: scope-online-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scope-online/openapi/scope-online-openapi-json-api-openapi.yml
- filename: scope-online-read-api-openapi.yml
  format: yaml
  label: Scope Read API
  slug: scope-online-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scope-online/openapi/scope-online-read-api-openapi.yml
- filename: scope-online-scope-api-api-openapi.yml
  format: yaml
  label: Scope Scope API
  slug: scope-online-scope-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scope-online/openapi/scope-online-scope-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scope.online
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 05:53:16 2027 GMT
  host: scope.online
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scope Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scope, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Scope
provider_slug: scope-online
slug: scope-online-domain-security
source_filename: scope-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scope.online\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 05:53:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scope.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scope-online/security/scope-online-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Marketing
- Automation
- SEO
- Visibility
- Company
---
