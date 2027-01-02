---
api_specs:
- filename: probeline-io-icd10-api-openapi.yml
  format: yaml
  label: ProbeLine Icd10 API
  slug: probeline-io-icd10-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-icd10-api-openapi.yml
- filename: probeline-io-implants-api-openapi.yml
  format: yaml
  label: ProbeLine Implants API
  slug: probeline-io-implants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-implants-api-openapi.yml
- filename: probeline-io-perio-api-openapi.yml
  format: yaml
  label: ProbeLine Perio API
  slug: probeline-io-perio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-perio-api-openapi.yml
- filename: probeline-io-reference-api-openapi.yml
  format: yaml
  label: ProbeLine Reference API
  slug: probeline-io-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-reference-api-openapi.yml
- filename: probeline-io-version-api-openapi.yml
  format: yaml
  label: ProbeLine Version API
  slug: probeline-io-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probeline-io/openapi/probeline-io-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: probeline.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 01:33:33 2027 GMT
  host: probeline.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ProbeLine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProbeLine, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ProbeLine
provider_slug: probeline-io
slug: probeline-io-domain-security
source_filename: probeline-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: probeline.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 01:33:33 2027 GMT\n  hsts: false\ndomains:\n- domain: probeline.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/probeline-io/security/probeline-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Dental
- Healthcare
- Clinical Decision Support
- ICD-10-CM
- x402
- MCP
- Agent-Native
- Medical Devices
---
