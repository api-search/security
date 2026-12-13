---
api_specs:
- filename: systemprompt-io-discovery-api-openapi.yml
  format: yaml
  label: systemprompt.io Discovery API
  slug: systemprompt-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systemprompt-io/openapi/systemprompt-io-discovery-api-openapi.yml
- filename: systemprompt-io-health-api-openapi.yml
  format: yaml
  label: systemprompt.io Health API
  slug: systemprompt-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systemprompt-io/openapi/systemprompt-io-health-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: systemprompt.io
  spf: true
hosts:
- cert_expires: Feb  4 09:19:24 2027 GMT
  host: systemprompt.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: systemprompt.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for systemprompt.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: systemprompt.io
provider_slug: systemprompt-io
slug: systemprompt-io-domain-security
source_filename: systemprompt-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: systemprompt.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 09:19:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: systemprompt.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/systemprompt-io/security/systemprompt-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Governance
- Enterprise
- Self-Hosted
---
