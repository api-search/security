---
api_specs:
- filename: impulse-dynamics-mcp-api-openapi.yml
  format: yaml
  label: Impulse Dynamics MCP API
  slug: impulse-dynamics-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulse-dynamics/openapi/impulse-dynamics-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: impulse-dynamics.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 05:04:01 2027 GMT
  host: impulse-dynamics.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Impulse Dynamics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Impulse Dynamics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Impulse Dynamics
provider_slug: impulse-dynamics
slug: impulse-dynamics-domain-security
source_filename: impulse-dynamics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: impulse-dynamics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:04:01 2027 GMT\n  hsts: false\ndomains:\n- domain: impulse-dynamics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/impulse-dynamics/security/impulse-dynamics-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Medical Devices
- Healthcare
- Cardiology
- Heart Failure
- Implantable Devices
- Health Tech
- Life Sciences
- Clinical Trials
- MCP
- WordPress
---
