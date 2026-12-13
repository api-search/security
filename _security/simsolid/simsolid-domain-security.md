---
api_specs:
- filename: simsolid-openapi-generated.yml
  format: yaml
  label: Simcenter Simsolid API
  slug: simsolid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simsolid/openapi/_ae-authored/simsolid-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: siemens.com
  spf: true
hosts:
- cert_expires: Jun  9 02:01:52 2027 GMT
  host: www.siemens.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Simcenter Simsolid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Simcenter Simsolid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Simcenter Simsolid
provider_slug: simsolid
slug: simsolid-domain-security
source_filename: simsolid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.siemens.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 02:01:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: siemens.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simsolid/security/simsolid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Simulation
- Structural-Analysis
- CAD integration
- mechanical simulation
---
