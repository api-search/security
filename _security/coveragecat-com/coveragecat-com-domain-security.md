---
api_specs:
- filename: coveragecat-com-agent-api-openapi.yml
  format: yaml
  label: Coverage Cat Agent API
  slug: coveragecat-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coveragecat-com/openapi/coveragecat-com-agent-api-openapi.yml
- filename: coveragecat-com-consumer-api-openapi.yml
  format: yaml
  label: Coverage Cat Consumer API
  slug: coveragecat-com-consumer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coveragecat-com/openapi/coveragecat-com-consumer-api-openapi.yml
- filename: coveragecat-com-intake-api-openapi.yml
  format: yaml
  label: Coverage Cat Intake API
  slug: coveragecat-com-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coveragecat-com/openapi/coveragecat-com-intake-api-openapi.yml
- filename: coveragecat-com-tools-api-openapi.yml
  format: yaml
  label: Coverage Cat Tools API
  slug: coveragecat-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coveragecat-com/openapi/coveragecat-com-tools-api-openapi.yml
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
  domain: coveragecat.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
  - postman
hosts:
- cert_expires: Jun 13 00:21:55 2027 GMT
  host: coveragecat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 13 00:21:55 2027 GMT
  host: www.coveragecat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Coverage Cat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coverage Cat, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Coverage Cat
provider_slug: coveragecat-com
slug: coveragecat-com-domain-security
source_filename: coveragecat-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coveragecat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 00:21:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.coveragecat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 00:21:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: coveragecat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coveragecat-com/security/coveragecat-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurance
- Insurance Broker
- Home Insurance
- Umbrella Insurance
- Auto Insurance
- AI Agents
- MCP
---
