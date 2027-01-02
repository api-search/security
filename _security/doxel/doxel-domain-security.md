---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 iodef "mailto:security@doxel.ai"
  - 0 issue "awstrust.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue ";"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: doxel.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 00:31:33 2027 GMT
  host: www.doxel.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Doxel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Doxel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Doxel
provider_slug: doxel
slug: doxel-domain-security
source_filename: doxel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.doxel.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 00:31:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: doxel.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 iodef \"mailto:security@doxel.ai\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \";\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/doxel/security/doxel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Construction
- Construction Technology
- Artificial Intelligence
- Computer Vision
- Reality Capture
- Progress Tracking
- BIM
- Building Information Modeling
- Earned Value
- Schedule Management
- Budget Tracking
- Capital Projects
- Data Center
- Healthcare Construction
- Industrial Construction
- Drones
- 360 Cameras
---
