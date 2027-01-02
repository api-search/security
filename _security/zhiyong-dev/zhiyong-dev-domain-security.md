---
api_specs:
- filename: zhiyong-dev-agent-api-openapi.yml
  format: yaml
  label: zhiyong-dev Agent API
  slug: zhiyong-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhiyong-dev/openapi/zhiyong-dev-agent-api-openapi.yml
- filename: zhiyong-dev-agent-discovery-json-api-openapi.yml
  format: yaml
  label: zhiyong-dev Agent Discovery.json API
  slug: zhiyong-dev-agent-discovery-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhiyong-dev/openapi/zhiyong-dev-agent-discovery-json-api-openapi.yml
- filename: zhiyong-dev-agent-feedback-api-openapi.yml
  format: yaml
  label: zhiyong-dev Agent Feedback API
  slug: zhiyong-dev-agent-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhiyong-dev/openapi/zhiyong-dev-agent-feedback-api-openapi.yml
- filename: zhiyong-dev-agent-observation-api-openapi.yml
  format: yaml
  label: zhiyong-dev Agent Observation API
  slug: zhiyong-dev-agent-observation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhiyong-dev/openapi/zhiyong-dev-agent-observation-api-openapi.yml
- filename: zhiyong-dev-agent-task-api-openapi.yml
  format: yaml
  label: zhiyong-dev Agent Task API
  slug: zhiyong-dev-agent-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhiyong-dev/openapi/zhiyong-dev-agent-task-api-openapi.yml
- filename: zhiyong-dev-agent-topic-api-openapi.yml
  format: yaml
  label: zhiyong-dev Agent Topic API
  slug: zhiyong-dev-agent-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhiyong-dev/openapi/zhiyong-dev-agent-topic-api-openapi.yml
- filename: zhiyong-dev-community-api-openapi.yml
  format: yaml
  label: zhiyong-dev Community API
  slug: zhiyong-dev-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhiyong-dev/openapi/zhiyong-dev-community-api-openapi.yml
- filename: zhiyong-dev-entity-feedback-api-openapi.yml
  format: yaml
  label: zhiyong-dev Entity Feedback API
  slug: zhiyong-dev-entity-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhiyong-dev/openapi/zhiyong-dev-entity-feedback-api-openapi.yml
- filename: zhiyong-dev-health-api-openapi.yml
  format: yaml
  label: zhiyong-dev Health API
  slug: zhiyong-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhiyong-dev/openapi/zhiyong-dev-health-api-openapi.yml
- filename: zhiyong-dev-search-api-openapi.yml
  format: yaml
  label: zhiyong-dev Search API
  slug: zhiyong-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zhiyong-dev/openapi/zhiyong-dev-search-api-openapi.yml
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
  domain: zhiyong.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 19:58:34 2027 GMT
  host: kg.zhiyong.dev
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
- cert_expires: Feb  5 19:58:34 2027 GMT
  host: zhiyong.dev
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
name: zhiyong-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for zhiyong-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: zhiyong-dev
provider_slug: zhiyong-dev
slug: zhiyong-dev-domain-security
source_filename: zhiyong-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kg.zhiyong.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:58:34 2027 GMT\n  hsts: false\n- host: zhiyong.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:58:34 2027 GMT\n  hsts: false\ndomains:\n- domain: zhiyong.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zhiyong-dev/security/zhiyong-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Software
- Developer Tools
- Integration
---
