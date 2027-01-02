---
api_specs:
- filename: rfp-ai-answers-api-openapi.yml
  format: yaml
  label: Dutchcode B.V. Answers API
  slug: rfp-ai-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rfp-ai/openapi/rfp-ai-answers-api-openapi.yml
- filename: rfp-ai-files-api-openapi.yml
  format: yaml
  label: Dutchcode B.V. Files API
  slug: rfp-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rfp-ai/openapi/rfp-ai-files-api-openapi.yml
- filename: rfp-ai-projects-api-openapi.yml
  format: yaml
  label: Dutchcode B.V. Projects API
  slug: rfp-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rfp-ai/openapi/rfp-ai-projects-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      target: rfp.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: rfp.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 04:27:36 2027 GMT
  host: rfp.ai
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dutchcode B.V. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dutchcode B.V., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Dutchcode B.V.
provider_slug: rfp-ai
slug: rfp-ai-domain-security
source_filename: rfp-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rfp.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 04:27:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rfp.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: rfp.ai\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/rfp-ai/security/rfp-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- RFP
- Automation
- Productivity
---
