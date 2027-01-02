---
api_specs:
- filename: pinheat-com-openapi.yml
  format: yaml
  label: PinHeat API
  slug: pinheat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinheat-com/openapi/pinheat-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: true
  domain: pinheat.com
  spf: true
hosts:
- cert_expires: Mar  7 02:42:32 2027 GMT
  host: pinheat.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PinHeat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PinHeat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: PinHeat
provider_slug: pinheat-com
slug: pinheat-com-domain-security
source_filename: pinheat-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinheat.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 02:42:32 2027 GMT\n  hsts: false\ndomains:\n- domain: pinheat.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinheat-com/security/pinheat-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Local SEO
- Google Maps
- Rank Tracking
- Geo-Grid
- Reviews
- AI Visibility
- MCP
---
