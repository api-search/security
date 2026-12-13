---
api_specs:
- filename: wattlas-io-openapi-generated.yml
  format: yaml
  label: Wattlas API
  slug: wattlas-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattlas-io/openapi/_ae-authored/wattlas-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: wattlas.io
  spf: true
hosts:
- cert_expires: Feb 26 04:22:32 2027 GMT
  host: wattlas.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wattlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wattlas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Wattlas
provider_slug: wattlas-io
slug: wattlas-io-domain-security
source_filename: wattlas-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wattlas.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:22:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wattlas.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wattlas-io/security/wattlas-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Data Center
- Energy
- Infrastructure
- Market Intelligence
- Permits
- MCP
---
