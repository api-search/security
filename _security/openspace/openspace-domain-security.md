---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: openspace.ai
  spf: true
hosts:
- cert_expires: Jan 25 02:05:25 2027 GMT
  host: www.openspace.ai
  hsts: true
  hsts_max_age: 31622400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenSpace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenSpace, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpenSpace
provider_slug: openspace
slug: openspace-domain-security
source_filename: openspace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openspace.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:05:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\ndomains:\n- domain: openspace.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openspace/security/openspace-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Construction Technology
- Visual Intelligence
- 360 Camera
- Jobsite Documentation
- Progress Tracking
- BIM
- Drone Imagery
- Computer Vision
- Artificial Intelligence
- Software-as-a-Service
- San Francisco
- Enterprise
- Construction
- Machine Learning
- Reality Capture
---
