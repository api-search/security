---
api_specs:
- filename: eudigo-eu-deadlines-api-openapi.yml
  format: yaml
  label: Eudigo Deadlines API
  slug: eudigo-eu-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eudigo-eu/openapi/eudigo-eu-deadlines-api-openapi.yml
- filename: eudigo-eu-developers-api-openapi.yml
  format: yaml
  label: Eudigo Developers API
  slug: eudigo-eu-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eudigo-eu/openapi/eudigo-eu-developers-api-openapi.yml
- filename: eudigo-eu-index-api-openapi.yml
  format: yaml
  label: Eudigo Index API
  slug: eudigo-eu-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eudigo-eu/openapi/eudigo-eu-index-api-openapi.yml
- filename: eudigo-eu-knowledge-api-openapi.yml
  format: yaml
  label: Eudigo Knowledge API
  slug: eudigo-eu-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eudigo-eu/openapi/eudigo-eu-knowledge-api-openapi.yml
- filename: eudigo-eu-registers-api-openapi.yml
  format: yaml
  label: Eudigo Registers API
  slug: eudigo-eu-registers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eudigo-eu/openapi/eudigo-eu-registers-api-openapi.yml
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
  domain: eudigo.eu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 19:58:19 2027 GMT
  host: eudigo.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 19:58:09 2027 GMT
  host: api.eudigo.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Eudigo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eudigo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Eudigo
provider_slug: eudigo-eu
slug: eudigo-eu-domain-security
source_filename: eudigo-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eudigo.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 19:58:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.eudigo.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 19:58:09 2027 GMT\n  hsts: null\ndomains:\n- domain: eudigo.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eudigo-eu/security/eudigo-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Identity
- EUDI Wallet
- EU
- Open Data
- Guides
---
