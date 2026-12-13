---
api_specs:
- filename: schedulesmcp-com-public-api-openapi.yml
  format: yaml
  label: SchedulesMCP Public API
  slug: schedulesmcp-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulesmcp-com/openapi/schedulesmcp-com-public-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: schedulesmcp.com
  spf: false
hosts:
- cert_expires: Jan 27 15:02:56 2027 GMT
  host: schedulesmcp.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SchedulesMCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SchedulesMCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SchedulesMCP
provider_slug: schedulesmcp-com
slug: schedulesmcp-com-domain-security
source_filename: schedulesmcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: schedulesmcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:02:56 2027 GMT\n  hsts: false\ndomains:\n- domain: schedulesmcp.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schedulesmcp-com/security/schedulesmcp-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Ocean Carrier Schedules
- Reliability
---
