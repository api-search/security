---
api_specs:
- filename: relux-works-inquiries-api-openapi.yml
  format: yaml
  label: Relux Works Inquiries API
  slug: relux-works-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relux-works/openapi/relux-works-inquiries-api-openapi.yml
- filename: relux-works-services-api-openapi.yml
  format: yaml
  label: Relux Works Services API
  slug: relux-works-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relux-works/openapi/relux-works-services-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: true
  domain: relux.works
  spf: true
hosts:
- cert_expires: Jan 30 21:31:02 2027 GMT
  host: relux.works
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Relux Works Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Relux Works, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Relux Works
provider_slug: relux-works
slug: relux-works-domain-security
source_filename: relux-works-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: relux.works\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 21:31:02 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: relux.works\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relux-works/security/relux-works-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- MVP
- Software Development
- Vibe-Code Rescue
- Backend Services
---
