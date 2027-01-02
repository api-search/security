---
api_specs:
- filename: converge-openapi-generated.yml
  format: yaml
  label: Converge API
  slug: converge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converge/openapi/_ae-authored/converge-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: runconverge.com
  spf: true
hosts:
- cert_expires: May  8 02:50:40 2027 GMT
  host: www.runconverge.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Converge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Converge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Converge
provider_slug: converge
slug: converge-domain-security
source_filename: converge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.runconverge.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 02:50:40 2027 GMT\n  hsts: false\ndomains:\n- domain: runconverge.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/converge/security/converge-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Marketing
- Advertising
- Direct to Consumer
- Growth
---
