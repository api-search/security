---
api_specs:
- filename: zerowidth-ai-caliper-api-openapi.yml
  format: yaml
  label: zerowidth-ai Caliper API
  slug: zerowidth-ai-caliper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerowidth-ai/openapi/zerowidth-ai-caliper-api-openapi.yml
- filename: zerowidth-ai-flows-api-openapi.yml
  format: yaml
  label: zerowidth-ai Flows API
  slug: zerowidth-ai-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerowidth-ai/openapi/zerowidth-ai-flows-api-openapi.yml
- filename: zerowidth-ai-knowledge-bases-api-openapi.yml
  format: yaml
  label: zerowidth-ai Knowledge Bases API
  slug: zerowidth-ai-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerowidth-ai/openapi/zerowidth-ai-knowledge-bases-api-openapi.yml
- filename: zerowidth-ai-ledger-api-openapi.yml
  format: yaml
  label: zerowidth-ai Ledger API
  slug: zerowidth-ai-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerowidth-ai/openapi/zerowidth-ai-ledger-api-openapi.yml
- filename: zerowidth-ai-shims-api-openapi.yml
  format: yaml
  label: zerowidth-ai Shims API
  slug: zerowidth-ai-shims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerowidth-ai/openapi/zerowidth-ai-shims-api-openapi.yml
- filename: zerowidth-ai-tasks-api-openapi.yml
  format: yaml
  label: zerowidth-ai Tasks API
  slug: zerowidth-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerowidth-ai/openapi/zerowidth-ai-tasks-api-openapi.yml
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
  domain: zerowidth.ai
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
- cert_expires: Jan 24 07:55:38 2027 GMT
  host: zerowidth.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 07:01:06 2027 GMT
  host: api.zerowidth.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: zerowidth-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for zerowidth-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: zerowidth-ai
provider_slug: zerowidth-ai
slug: zerowidth-ai-domain-security
source_filename: zerowidth-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zerowidth.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 07:55:38 2027 GMT\n  hsts: false\n- host: api.zerowidth.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 07:01:06 2027 GMT\n  hsts: null\ndomains:\n- domain: zerowidth.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zerowidth-ai/security/zerowidth-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Automation
- Consulting
- Software-as-a-Service
- Platform
---
