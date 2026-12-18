---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: kairoxsys.com
  spf: true
hosts:
- cert_expires: Mar 11 12:13:49 2027 GMT
  host: www.kairoxsys.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kairox Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kairox Systems, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Kairox Systems
provider_slug: kairox-systems
slug: kairox-systems-domain-security
source_filename: kairox-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kairoxsys.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 12:13:49 2027 GMT\n  hsts: false\ndomains:\n- domain: kairoxsys.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kairox-systems/security/kairox-systems-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Defense
- Drones
- Unmanned Systems
- Aerospace
- Maritime
- Robotics
---
