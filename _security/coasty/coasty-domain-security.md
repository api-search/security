---
api_specs:
- filename: coasty-keys-api-openapi.yml
  format: yaml
  label: Coasty Keys API
  slug: coasty-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-keys-api-openapi.yml
- filename: coasty-machines-api-openapi.yml
  format: yaml
  label: Coasty Machines API
  slug: coasty-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-machines-api-openapi.yml
- filename: coasty-predict-api-openapi.yml
  format: yaml
  label: Coasty Predict API
  slug: coasty-predict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-predict-api-openapi.yml
- filename: coasty-runs-api-openapi.yml
  format: yaml
  label: Coasty Runs API
  slug: coasty-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-runs-api-openapi.yml
- filename: coasty-schedules-api-openapi.yml
  format: yaml
  label: Coasty Schedules API
  slug: coasty-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-schedules-api-openapi.yml
- filename: coasty-sessions-api-openapi.yml
  format: yaml
  label: Coasty Sessions API
  slug: coasty-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-sessions-api-openapi.yml
- filename: coasty-triggers-api-openapi.yml
  format: yaml
  label: Coasty Triggers API
  slug: coasty-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-triggers-api-openapi.yml
- filename: coasty-workflows-api-openapi.yml
  format: yaml
  label: Coasty Workflows API
  slug: coasty-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coasty/openapi/coasty-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coasty.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 05:38:52 2027 GMT
  host: coasty.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Coasty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coasty, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Coasty
provider_slug: coasty
slug: coasty-domain-security
source_filename: coasty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coasty.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 05:38:52 2027 GMT\n  hsts: false\ndomains:\n- domain: coasty.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coasty/security/coasty-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Computer Use
- AI Agents
- Automation
- RPA
- Desktop Automation
- Browser Automation
- MCP
- Virtual Machines
- Developer Tools
---
