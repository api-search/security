---
api_specs:
- filename: snu-oai-pmh-api-openapi.yml
  format: yaml
  label: Seoul National University OAI PMH API
  slug: snu-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snu/openapi/snu-oai-pmh-api-openapi.yml
- filename: snu-open-search-api-openapi.yml
  format: yaml
  label: Seoul National University Open Search API
  slug: snu-open-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snu/openapi/snu-open-search-api-openapi.yml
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
  domain: snu.ac.kr
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jun 19 07:38:13 2027 GMT
  host: en.snu.ac.kr
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 31 09:46:19 2026 GMT
  host: kafegw.snu.ac.kr
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 31 09:46:33 2026 GMT
  host: lib.snu.ac.kr
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Seoul National University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Seoul National University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Seoul National University
provider_slug: snu
slug: snu-domain-security
source_filename: snu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: en.snu.ac.kr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 07:38:13 2027 GMT\n  hsts: null\n- host: kafegw.snu.ac.kr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 09:46:19 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: lib.snu.ac.kr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 09:46:33 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: snu.ac.kr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snu/security/snu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- South Korea
- Research
- Research Data
- Institutional Repository
- Research Repository
- Identity Federation
- OAI-PMH
- SAML
- Open Access
- Library
- National University
---
