---
api_specs:
- filename: plansend-io-channels-api-openapi.yml
  format: yaml
  label: PlanSend Channels API
  slug: plansend-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-channels-api-openapi.yml
- filename: plansend-io-jobs-api-openapi.yml
  format: yaml
  label: PlanSend Jobs API
  slug: plansend-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-jobs-api-openapi.yml
- filename: plansend-io-media-api-openapi.yml
  format: yaml
  label: PlanSend Media API
  slug: plansend-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-media-api-openapi.yml
- filename: plansend-io-metrics-api-openapi.yml
  format: yaml
  label: PlanSend Metrics API
  slug: plansend-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-metrics-api-openapi.yml
- filename: plansend-io-plansend-rest-api-api-openapi.yml
  format: yaml
  label: PlanSend PlanSend REST API
  slug: plansend-io-plansend-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-plansend-rest-api-api-openapi.yml
- filename: plansend-io-posts-api-openapi.yml
  format: yaml
  label: PlanSend Posts API
  slug: plansend-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-posts-api-openapi.yml
- filename: plansend-io-workspaces-api-openapi.yml
  format: yaml
  label: PlanSend Workspaces API
  slug: plansend-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-workspaces-api-openapi.yml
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
  domain: plansend.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 07:03:31 2027 GMT
  host: plansend.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PlanSend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlanSend, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PlanSend
provider_slug: plansend-io
slug: plansend-io-domain-security
source_filename: plansend-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plansend.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 07:03:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: plansend.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plansend-io/security/plansend-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- Scheduling
- Content Approval
- Marketing Agencies
- MCP
- AI Agents
- Publishing
---
