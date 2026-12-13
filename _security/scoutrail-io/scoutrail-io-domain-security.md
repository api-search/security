---
api_specs:
- filename: scoutrail-io-agent-api-openapi.yml
  format: yaml
  label: ScoutRail Agent API
  slug: scoutrail-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutrail-io/openapi/scoutrail-io-agent-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scoutrail.io
  spf: true
hosts:
- cert_expires: Feb 13 12:19:10 2027 GMT
  host: scoutrail.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ScoutRail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScoutRail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ScoutRail
provider_slug: scoutrail-io
slug: scoutrail-io-domain-security
source_filename: scoutrail-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scoutrail.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:19:10 2027 GMT\n  hsts: false\ndomains:\n- domain: scoutrail.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scoutrail-io/security/scoutrail-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- QR Codes
- Lead Generation
- South Africa
---
