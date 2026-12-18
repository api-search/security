---
api_specs:
- filename: egoist-machines-academic-api-openapi.yml
  format: yaml
  label: Egoist Machines Academic API
  slug: egoist-machines-academic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-academic-api-openapi.yml
- filename: egoist-machines-agent-api-openapi.yml
  format: yaml
  label: Egoist Machines Agent API
  slug: egoist-machines-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-agent-api-openapi.yml
- filename: egoist-machines-models-api-openapi.yml
  format: yaml
  label: Egoist Machines Models API
  slug: egoist-machines-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-models-api-openapi.yml
- filename: egoist-machines-partner-api-openapi.yml
  format: yaml
  label: Egoist Machines Partner API
  slug: egoist-machines-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-partner-api-openapi.yml
- filename: egoist-machines-rewrites-api-openapi.yml
  format: yaml
  label: Egoist Machines Rewrites API
  slug: egoist-machines-rewrites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-rewrites-api-openapi.yml
- filename: egoist-machines-writes-api-openapi.yml
  format: yaml
  label: Egoist Machines Writes API
  slug: egoist-machines-writes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-writes-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: ego.ist
  spf: true
hosts:
- cert_expires: Jan 24 22:05:02 2027 GMT
  host: ink.ego.ist
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Egoist Machines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Egoist Machines, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Egoist Machines
provider_slug: egoist-machines
slug: egoist-machines-domain-security
source_filename: egoist-machines-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ink.ego.ist\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:05:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ego.ist\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/egoist-machines/security/egoist-machines-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Writing
- Personal Context
- MCP
- Identity
- Y Combinator
---
