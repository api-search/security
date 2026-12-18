---
api_specs:
- filename: floweq-checks-api-openapi.yml
  format: yaml
  label: FlowEQ Checks API
  slug: floweq-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/floweq/openapi/floweq-checks-api-openapi.yml
- filename: floweq-connections-api-openapi.yml
  format: yaml
  label: FlowEQ Connections API
  slug: floweq-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/floweq/openapi/floweq-connections-api-openapi.yml
- filename: floweq-events-api-openapi.yml
  format: yaml
  label: FlowEQ Events API
  slug: floweq-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/floweq/openapi/floweq-events-api-openapi.yml
- filename: floweq-records-api-openapi.yml
  format: yaml
  label: FlowEQ Records API
  slug: floweq-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/floweq/openapi/floweq-records-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: floweq.com
  spf: true
hosts:
- cert_expires: Mar  6 05:52:27 2027 GMT
  host: www.floweq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FlowEQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlowEQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: FlowEQ
provider_slug: floweq
slug: floweq-domain-security
source_filename: floweq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.floweq.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 05:52:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: floweq.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/floweq/security/floweq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Workflow Automation
- No-Code
- Decision Trees
- Customer Service
- Process Management
- Salesforce
- Zendesk
---
