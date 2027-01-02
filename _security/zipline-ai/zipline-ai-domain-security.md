---
api_specs:
- filename: zipline-ai-fetch-api-openapi.yml
  format: yaml
  label: Zipline Ai Fetch API
  slug: zipline-ai-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zipline-ai/openapi/zipline-ai-fetch-api-openapi.yml
- filename: zipline-ai-health-api-openapi.yml
  format: yaml
  label: Zipline Ai Health API
  slug: zipline-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zipline-ai/openapi/zipline-ai-health-api-openapi.yml
- filename: zipline-ai-schema-api-openapi.yml
  format: yaml
  label: Zipline Ai Schema API
  slug: zipline-ai-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zipline-ai/openapi/zipline-ai-schema-api-openapi.yml
- filename: zipline-ai-workflow-api-openapi.yml
  format: yaml
  label: Zipline Ai Workflow API
  slug: zipline-ai-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zipline-ai/openapi/zipline-ai-workflow-api-openapi.yml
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
  domain: zipline.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 19:30:53 2027 GMT
  host: zipline.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zipline Ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zipline Ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zipline Ai
provider_slug: zipline-ai
slug: zipline-ai-domain-security
source_filename: zipline-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zipline.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:30:53 2027 GMT\n  hsts: false\ndomains:\n- domain: zipline.ai\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zipline-ai/security/zipline-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
