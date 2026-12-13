---
api_specs:
- filename: pendnt-dev-openapi-generated.yml
  format: yaml
  label: Pendnt API
  slug: pendnt-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendnt-dev/openapi/_ae-authored/pendnt-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pendnt.dev
  spf: true
hosts:
- cert_expires: Jan 25 03:45:16 2027 GMT
  host: pendnt.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pendnt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pendnt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Pendnt
provider_slug: pendnt-dev
slug: pendnt-dev-domain-security
source_filename: pendnt-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pendnt.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 03:45:16 2027 GMT\n  hsts: false\ndomains:\n- domain: pendnt.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pendnt-dev/security/pendnt-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Automation
- Artificial Intelligence
- Agents
- Headless
- Cron
- Webhook
---
