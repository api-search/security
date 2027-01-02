---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: vividflow.org
  spf: true
hosts:
- cert_expires: Mar  5 11:38:38 2027 GMT
  host: vividflow.org
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VividFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VividFlow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VividFlow
provider_slug: vividflow-org
slug: vividflow-org-domain-security
source_filename: vividflow-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vividflow.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 11:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: vividflow.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vividflow-org/security/vividflow-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Image-to-Video
- Cinemagraph
---
