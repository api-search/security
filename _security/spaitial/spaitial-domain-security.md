---
api_specs:
- filename: spaitial-files-api-openapi.yml
  format: yaml
  label: SpAItial Files API
  slug: spaitial-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaitial/openapi/spaitial-files-api-openapi.yml
- filename: spaitial-models-api-openapi.yml
  format: yaml
  label: SpAItial Models API
  slug: spaitial-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaitial/openapi/spaitial-models-api-openapi.yml
- filename: spaitial-panoramas-api-openapi.yml
  format: yaml
  label: SpAItial Panoramas API
  slug: spaitial-panoramas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaitial/openapi/spaitial-panoramas-api-openapi.yml
- filename: spaitial-worlds-api-openapi.yml
  format: yaml
  label: SpAItial Worlds API
  slug: spaitial-worlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaitial/openapi/spaitial-worlds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spaitial.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 20 09:26:41 2027 GMT
  host: www.spaitial.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 09:20:43 2027 GMT
  host: docs.spaitial.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 09:17:43 2027 GMT
  host: api.spaitial.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SpAItial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpAItial, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SpAItial
provider_slug: spaitial
slug: spaitial-domain-security
source_filename: spaitial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spaitial.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 09:26:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.spaitial.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 09:20:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.spaitial.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 09:17:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: spaitial.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spaitial/security/spaitial-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Spatial AI
- World Models
- 3D
- Gaussian Splatting
- Generative AI
- Developer API
- MCP
---
