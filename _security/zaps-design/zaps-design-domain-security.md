---
api_specs:
- filename: zaps-design-agentic-api-openapi.yml
  format: yaml
  label: Zaps Agentic API
  slug: zaps-design-agentic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaps-design/openapi/zaps-design-agentic-api-openapi.yml
- filename: zaps-design-make-api-openapi.yml
  format: yaml
  label: Zaps Make API
  slug: zaps-design-make-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaps-design/openapi/zaps-design-make-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zaps.design
  spf: true
hosts:
- cert_expires: Jan 17 19:38:09 2027 GMT
  host: zaps.design
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zaps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zaps, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zaps
provider_slug: zaps-design
slug: zaps-design-domain-security
source_filename: zaps-design-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zaps.design\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:38:09 2027 GMT\n  hsts: false\ndomains:\n- domain: zaps.design\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zaps-design/security/zaps-design-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Mobile
- Creative
- Social Media
- Templates
- Photo Editing
---
