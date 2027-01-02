---
api_specs:
- filename: howtoaijobs-com-ask-api-openapi.yml
  format: yaml
  label: HowToAIjob Ask API
  slug: howtoaijobs-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-ask-api-openapi.yml
- filename: howtoaijobs-com-badge-api-openapi.yml
  format: yaml
  label: HowToAIjob Badge API
  slug: howtoaijobs-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-badge-api-openapi.yml
- filename: howtoaijobs-com-changelog-api-openapi.yml
  format: yaml
  label: HowToAIjob Changelog API
  slug: howtoaijobs-com-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-changelog-api-openapi.yml
- filename: howtoaijobs-com-domain-check-api-openapi.yml
  format: yaml
  label: HowToAIjob Domain Check API
  slug: howtoaijobs-com-domain-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-domain-check-api-openapi.yml
- filename: howtoaijobs-com-eligibility-json-api-openapi.yml
  format: yaml
  label: HowToAIjob Eligibility.json API
  slug: howtoaijobs-com-eligibility-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-eligibility-json-api-openapi.yml
- filename: howtoaijobs-com-feed-api-openapi.yml
  format: yaml
  label: HowToAIjob Feed API
  slug: howtoaijobs-com-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-feed-api-openapi.yml
- filename: howtoaijobs-com-jobs-json-api-openapi.yml
  format: yaml
  label: HowToAIjob Jobs.json API
  slug: howtoaijobs-com-jobs-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-jobs-json-api-openapi.yml
- filename: howtoaijobs-com-live-jobs-json-api-openapi.yml
  format: yaml
  label: HowToAIjob Live Jobs.json API
  slug: howtoaijobs-com-live-jobs-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-live-jobs-json-api-openapi.yml
- filename: howtoaijobs-com-live-jobs-meta-json-api-openapi.yml
  format: yaml
  label: HowToAIjob Live Jobs Meta.json API
  slug: howtoaijobs-com-live-jobs-meta-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-live-jobs-meta-json-api-openapi.yml
- filename: howtoaijobs-com-markdown-api-openapi.yml
  format: yaml
  label: HowToAIjob Markdown API
  slug: howtoaijobs-com-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-markdown-api-openapi.yml
- filename: howtoaijobs-com-mcp-api-openapi.yml
  format: yaml
  label: HowToAIjob MCP API
  slug: howtoaijobs-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: howtoaijobs.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 22:27:34 2027 GMT
  host: howtoaijobs.com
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
name: HowToAIjob Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HowToAIjob, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HowToAIjob
provider_slug: howtoaijobs-com
slug: howtoaijobs-com-domain-security
source_filename: howtoaijobs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: howtoaijobs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 22:27:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: howtoaijobs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/howtoaijobs-com/security/howtoaijobs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI
- Jobs
- Remote
- Directory
---
