---
api_specs:
- filename: plate-to-openapi-generated.yml
  format: yaml
  label: Plate API
  slug: plate-to-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plate-to/openapi/_ae-authored/plate-to-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: plate.to
  spf: true
hosts:
- cert_expires: Dec 31 23:21:26 2026 GMT
  host: plate.to
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Plate
provider_slug: plate-to
slug: plate-to-domain-security
source_filename: plate-to-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plate.to\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 23:21:26 2026 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: plate.to\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plate-to/security/plate-to-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Task Management
- Collaboration
- Productivity
- Automation
- Platform
---
