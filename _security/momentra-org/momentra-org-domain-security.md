---
api_specs:
- filename: momentra-org-openapi.yml
  format: yaml
  label: Momentra Events API
  slug: momentra-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/momentra-org/openapi/momentra-org-openapi.yml
- filename: momentra-org-zeroclick-agent-openapi.yml
  format: yaml
  label: Momentra ZeroClick Agent API
  slug: momentra-zeroclick-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/momentra-org/openapi/momentra-org-zeroclick-agent-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: momentra.org
  spf: true
hosts:
- cert_expires: Mar  2 16:56:29 2027 GMT
  host: momentra.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Momentra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Momentra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Momentra
provider_slug: momentra-org
slug: momentra-org-domain-security
source_filename: momentra-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: momentra.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 16:56:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: momentra.org\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/momentra-org/security/momentra-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Event
- Local Events
- Calendar
- Event Data
- MCP
- Agents
---
