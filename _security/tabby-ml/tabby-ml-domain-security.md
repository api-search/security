---
api_specs:
- filename: tabby-ml-completions-api-openapi.yml
  format: yaml
  label: Tabby Completions API
  slug: tabby-ml-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabby-ml/openapi/tabby-ml-completions-api-openapi.yml
- filename: tabby-ml-events-api-openapi.yml
  format: yaml
  label: Tabby Events API
  slug: tabby-ml-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabby-ml/openapi/tabby-ml-events-api-openapi.yml
- filename: tabby-ml-health-api-openapi.yml
  format: yaml
  label: Tabby Health API
  slug: tabby-ml-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabby-ml/openapi/tabby-ml-health-api-openapi.yml
- filename: tabby-ml-ingestion-api-openapi.yml
  format: yaml
  label: Tabby Ingestion API
  slug: tabby-ml-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabby-ml/openapi/tabby-ml-ingestion-api-openapi.yml
- filename: tabby-ml-models-api-openapi.yml
  format: yaml
  label: Tabby Models API
  slug: tabby-ml-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabby-ml/openapi/tabby-ml-models-api-openapi.yml
- filename: tabby-ml-chat-completions-api-openapi.yml
  format: yaml
  label: Tabby Chat Completions API
  slug: tabby-ml-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabby-ml/openapi/tabby-ml-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tabbyml.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 09:46:50 2027 GMT
  host: www.tabbyml.com
  hsts: null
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
- cert_expires: Mar  3 16:57:08 2027 GMT
  host: tabby.tabbyml.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tabby Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tabby, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tabby
provider_slug: tabby-ml
slug: tabby-ml-domain-security
source_filename: tabby-ml-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tabbyml.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:46:50 2027 GMT\n  hsts: null\n- host: tabby.tabbyml.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 16:57:08 2027 GMT\n  hsts: false\ndomains:\n- domain: tabbyml.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tabby-ml/security/tabby-ml-domain-security.yml
summary_line: TLSv1.3
tags:
- AI Coding Assistant
- Code Completion
- Open Source
- Developer Tools
- LLM
- Artificial Intelligence
- Self-Hosted
- Code Generation
- Copilot Alternative
---
