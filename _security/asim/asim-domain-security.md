---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: asim.sh
  spf: true
hosts:
- cert_expires: Jan 30 20:25:03 2027 GMT
  host: asim.sh
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: aSim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for aSim, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: aSim
provider_slug: asim
slug: asim-domain-security
source_filename: asim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: asim.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 20:25:03 2027 GMT\n  hsts: false\ndomains:\n- domain: asim.sh\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/asim/security/asim-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Mini Apps
- Community
---
