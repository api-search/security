---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-26'
    index:
    - alpn:
      - h2
      target: thekairos.app
    published: true
  dnssec: true
  domain: thekairos.app
  spf: true
hosts:
- cert_expires: Feb 23 09:13:01 2027 GMT
  host: thekairos.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kairos Connect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kairos Connect, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Kairos Connect
provider_slug: thekairos-app
slug: thekairos-app-domain-security
source_filename: thekairos-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thekairos.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:13:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thekairos.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: true\n    index:\n    - target: thekairos.app\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/thekairos-app/security/thekairos-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Workspace
- Collaboration
- Finance
- Artificial Intelligence
- Netherlands
---
