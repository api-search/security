---
api_specs:
- filename: unotes-net-free-tools-api-openapi.yml
  format: yaml
  label: uNotes Free tools API
  slug: unotes-net-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unotes-net/openapi/unotes-net-free-tools-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: unotes.net
  spf: true
hosts:
- cert_expires: Jan 25 14:31:10 2027 GMT
  host: unotes.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: uNotes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for uNotes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: uNotes
provider_slug: unotes-net
slug: unotes-net-domain-security
source_filename: unotes-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unotes.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 14:31:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: unotes.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unotes-net/security/unotes-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Student Platform
- Artificial Intelligence
- Notes
- Community
---
