---
api_specs:
- filename: tryhamster-com-openapi-generated.yml
  format: yaml
  label: Hamster API
  slug: tryhamster-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryhamster-com/openapi/_ae-authored/tryhamster-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: tryhamster.com
  spf: true
hosts:
- cert_expires: Jan 22 06:02:16 2027 GMT
  host: tryhamster.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hamster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hamster, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hamster
provider_slug: tryhamster-com
slug: tryhamster-com-domain-security
source_filename: tryhamster-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tryhamster.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 06:02:16 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: tryhamster.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryhamster-com/security/tryhamster-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Goals
- Initiatives
- Briefs
- Plans
- Cloud Agents
- Collaboration
- AI Agents
---
