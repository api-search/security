---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: fourgrowers.com
  spf: true
hosts:
- cert_expires: Mar  1 04:58:49 2027 GMT
  host: fourgrowers.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Four Growers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Four Growers, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Four Growers
provider_slug: four-growers
slug: four-growers-domain-security
source_filename: four-growers-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fourgrowers.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 04:58:49 2027 GMT\n  hsts: false\ndomains:\n- domain: fourgrowers.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/four-growers/security/four-growers-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agriculture
- Robotics
- Artificial Intelligence
- Precision Agriculture
- Software-as-a-Service
---
