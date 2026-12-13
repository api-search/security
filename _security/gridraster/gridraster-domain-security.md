---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: gridraster.com
  spf: true
hosts:
- cert_expires: May 15 16:45:54 2027 GMT
  host: gridraster.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GridRaster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GridRaster, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GridRaster
provider_slug: gridraster
slug: gridraster-domain-security
source_filename: gridraster-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gridraster.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 15 16:45:54 2027 GMT\n  hsts: false\ndomains:\n- domain: gridraster.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gridraster/security/gridraster-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Spatial Intelligence
- Automation
- Robotics
- Mixed Reality
---
