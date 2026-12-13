---
api_specs:
- filename: abb-robotics-openapi-generated.yml
  format: yaml
  label: ABB Robotics API
  slug: abb-robotics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abb-robotics/openapi/_ae-authored/abb-robotics-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: global.abb
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: abb.com
  spf: true
hosts:
- cert_expires: Jun 10 23:59:59 2027 GMT
  host: global.abb
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: new.abb.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: developercenter.robotstudio.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ABB Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ABB Robotics, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ABB Robotics
provider_slug: abb-robotics
slug: abb-robotics-domain-security
source_filename: abb-robotics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: global.abb\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: new.abb.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: null\n- host: developercenter.robotstudio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: global.abb\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: abb.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abb-robotics/security/abb-robotics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Robotics
- Industrial Robotics
- Industrial Automation
- Manufacturing
- Robot Controllers
- Omni Core
- Robot Studio
- RAPID
- Collaborative Robots
- Cobots
- Welding
- Painting
- Material Handling
- Picking and Packing
- Discrete Automation
- Robot Web Services
- REST
- WebSocket
---
