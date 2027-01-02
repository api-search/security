---
api_specs:
- filename: jcode-openapi-generated.yml
  format: yaml
  label: Jcode API
  slug: jcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jcode/openapi/_ae-authored/jcode-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: jcode.sh
  spf: true
hosts:
- cert_expires: Jan 30 04:10:14 2027 GMT
  host: jcode.sh
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jcode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jcode, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Jcode
provider_slug: jcode
slug: jcode-domain-security
source_filename: jcode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jcode.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:10:14 2027 GMT\n  hsts: false\ndomains:\n- domain: jcode.sh\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jcode/security/jcode-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Open Source
- Artificial Intelligence
- Terminal
- Rust
---
