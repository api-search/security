---
api_specs:
- filename: vigilnotary-com-agent-api-openapi.yml
  format: yaml
  label: Vigil Agent API
  slug: vigilnotary-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vigilnotary-com/openapi/vigilnotary-com-agent-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: vigilnotary.com
  spf: true
hosts:
- cert_expires: Jan 23 01:08:00 2027 GMT
  host: vigilnotary.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vigil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vigil, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vigil
provider_slug: vigilnotary-com
slug: vigilnotary-com-domain-security
source_filename: vigilnotary-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vigilnotary.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 01:08:00 2027 GMT\n  hsts: null\ndomains:\n- domain: vigilnotary.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vigilnotary-com/security/vigilnotary-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Trust
- Security
- Agents
- Infrastructure
---
