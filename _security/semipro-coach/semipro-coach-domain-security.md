---
api_specs:
- filename: semipro-coach-event-demands-api-openapi.yml
  format: yaml
  label: SEMIPRO Coach Event Demands API
  slug: semipro-coach-event-demands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semipro-coach/openapi/semipro-coach-event-demands-api-openapi.yml
- filename: semipro-coach-health-api-openapi.yml
  format: yaml
  label: SEMIPRO Coach Health API
  slug: semipro-coach-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semipro-coach/openapi/semipro-coach-health-api-openapi.yml
- filename: semipro-coach-mcp-api-openapi.yml
  format: yaml
  label: SEMIPRO Coach MCP API
  slug: semipro-coach-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semipro-coach/openapi/semipro-coach-mcp-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: semipro.coach
  spf: false
hosts:
- cert_expires: Feb 22 02:15:48 2027 GMT
  host: semipro.coach
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SEMIPRO Coach Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SEMIPRO Coach, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: SEMIPRO Coach
provider_slug: semipro-coach
slug: semipro-coach-domain-security
source_filename: semipro-coach-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: semipro.coach\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 02:15:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: semipro.coach\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/semipro-coach/security/semipro-coach-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Coaching
- Athlete
- Performance
- Event Planning
- Sports Tech
---
