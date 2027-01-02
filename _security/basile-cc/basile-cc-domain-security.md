---
api_specs:
- filename: basile-cc-enrichissement-api-openapi.yml
  format: yaml
  label: Basile Enrichissement API
  slug: basile-cc-enrichissement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basile-cc/openapi/basile-cc-enrichissement-api-openapi.yml
- filename: basile-cc-entreprises-api-openapi.yml
  format: yaml
  label: Basile Entreprises API
  slug: basile-cc-entreprises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basile-cc/openapi/basile-cc-entreprises-api-openapi.yml
- filename: basile-cc-personnes-api-openapi.yml
  format: yaml
  label: Basile Personnes API
  slug: basile-cc-personnes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basile-cc/openapi/basile-cc-personnes-api-openapi.yml
- filename: basile-cc-suggestions-api-openapi.yml
  format: yaml
  label: Basile Suggestions API
  slug: basile-cc-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basile-cc/openapi/basile-cc-suggestions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: basile.cc
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 11:47:57 2027 GMT
  host: www.basile.cc
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 16:30:55 2027 GMT
  host: docs.basile.cc
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  1 00:18:21 2027 GMT
  host: api.basile.cc
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Basile Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Basile, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Basile
provider_slug: basile-cc
slug: basile-cc-domain-security
source_filename: basile-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.basile.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 11:47:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.basile.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 16:30:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.basile.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 00:18:21 2027 GMT\n  hsts: null\ndomains:\n- domain: basile.cc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/basile-cc/security/basile-cc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- B2B
- Data
- Leads
- French
- Software-as-a-Service
---
