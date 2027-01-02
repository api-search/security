---
api_specs:
- filename: balancos-ai-bcb-api-openapi.yml
  format: yaml
  label: Balanços.AI BCB API
  slug: balancos-ai-bcb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balancos-ai/openapi/balancos-ai-bcb-api-openapi.yml
- filename: balancos-ai-cvm-api-openapi.yml
  format: yaml
  label: Balanços.AI CVM API
  slug: balancos-ai-cvm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balancos-ai/openapi/balancos-ai-cvm-api-openapi.yml
- filename: balancos-ai-empresas-api-openapi.yml
  format: yaml
  label: Balanços.AI Empresas API
  slug: balancos-ai-empresas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balancos-ai/openapi/balancos-ai-empresas-api-openapi.yml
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
  domain: balancos.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  7 17:12:54 2027 GMT
  host: balancos.ai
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
- cert_expires: Feb 13 15:24:01 2027 GMT
  host: api.balancos.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Balanços.AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Balanços.AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Balanços.AI
provider_slug: balancos-ai
slug: balancos-ai-domain-security
source_filename: balancos-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: balancos.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 17:12:54 2027 GMT\n  hsts: false\n- host: api.balancos.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:24:01 2027 GMT\n  hsts: null\ndomains:\n- domain: balancos.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/balancos-ai/security/balancos-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Brazil
- Public Data
- Financial Statements
---
