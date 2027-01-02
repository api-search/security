---
api_specs:
- filename: frigate-openapi-generated.yml
  format: yaml
  label: Frigate NVR API
  slug: frigate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frigate/openapi/_ae-authored/frigate-openapi-generated.yml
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
  domain: frigate.video
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: May 13 14:01:53 2027 GMT
  host: frigate.video
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 09:31:39 2027 GMT
  host: docs.frigate.video
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Frigate NVR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Frigate NVR, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Frigate NVR
provider_slug: frigate
slug: frigate-domain-security
source_filename: frigate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: frigate.video\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 14:01:53 2027 GMT\n  hsts: false\n- host: docs.frigate.video\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 09:31:39 2027 GMT\n  hsts: false\ndomains:\n- domain: frigate.video\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/frigate/security/frigate-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Video
- Surveillance
- Open Source
- Artificial Intelligence
---
