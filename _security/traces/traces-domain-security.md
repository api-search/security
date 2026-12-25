---
api_specs:
- filename: traces-event-api-openapi.yml
  format: yaml
  label: Traces Event API
  slug: traces-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traces/openapi/traces-event-api-openapi.yml
- filename: traces-health-api-openapi.yml
  format: yaml
  label: Traces Health API
  slug: traces-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traces/openapi/traces-health-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - cdn.webflow.com.
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: traces.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 16:25:30 2027 GMT
  host: www.traces.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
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
name: Traces Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Traces, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=quarantine).'
provider_name: Traces
provider_slug: traces
slug: traces-domain-security
source_filename: traces-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.traces.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:25:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: traces.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - cdn.webflow.com.\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traces/security/traces-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Computer Vision
- Video Analytics
- Video Surveillance
- Physical Security
- False Alarm Filtering
---
