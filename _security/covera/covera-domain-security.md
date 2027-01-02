---
api_specs:
- filename: covera-openapi.json
  format: json
  label: Covera API
  slug: covera-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/covera/openapi/covera-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: covera-agents.com
  spf: true
hosts:
- cert_expires: Jan 15 11:49:24 2027 GMT
  host: covera-agents.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Covera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Covera, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Covera
provider_slug: covera
slug: covera-domain-security
source_filename: covera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: covera-agents.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 11:49:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: covera-agents.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/covera/security/covera-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Insurance
- Agents
- Automation
- Software-as-a-Service
---
