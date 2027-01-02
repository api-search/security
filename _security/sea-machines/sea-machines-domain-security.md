---
api_specs:
- filename: sea-machines-openapi.yml
  format: yaml
  label: SMLink Streaming-API
  slug: smlink-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sea-machines/openapi/_original/sea-machines-openapi.yml
- filename: sea-machines-openapi.yml
  format: yaml
  label: SMLink Control-API
  slug: smlink-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sea-machines/openapi/_original/sea-machines-openapi.yml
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
  domain: sea-machines.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Feb  5 16:47:55 2027 GMT
  host: sea-machines.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sea Machines Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sea Machines Robotics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sea Machines Robotics
provider_slug: sea-machines
slug: sea-machines-domain-security
source_filename: sea-machines-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sea-machines.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 16:47:55 2027 GMT\n  hsts: false\ndomains:\n- domain: sea-machines.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sea-machines/security/sea-machines-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Marine
- Autonomy
- Robotics
- Maritime
- Computer Vision
- Telemetry
---
