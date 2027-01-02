---
api_specs:
- filename: suumer-com-events-openapi.yml
  format: yaml
  label: Suumer Events API
  slug: events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suumer-com/openapi/suumer-com-events-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: suumer.com
  spf: true
hosts:
- cert_expires: Feb  7 06:52:31 2027 GMT
  host: suumer.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Suumer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Suumer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Suumer
provider_slug: suumer-com
slug: suumer-com-domain-security
source_filename: suumer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: suumer.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:52:31 2027 GMT\n  hsts: false\ndomains:\n- domain: suumer.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suumer-com/security/suumer-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Event
- Local Events
- Things To Do
- Open Data
- MCP
- United States
---
