---
description: ''
domains:
- caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue ";"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: mmbnetworks.com
  spf: true
hosts:
- cert_expires: Feb 16 21:29:33 2027 GMT
  host: mmbnetworks.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mmbnetworks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mmbnetworks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mmbnetworks
provider_slug: mmbnetworks
slug: mmbnetworks-domain-security
source_filename: mmbnetworks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mmbnetworks.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 21:29:33 2027 GMT\n  hsts: false\ndomains:\n- domain: mmbnetworks.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \";\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mmbnetworks/security/mmbnetworks-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- IoT
- Connectivity
- Zigbee
- Bluetooth
- Wi-Fi
- Threads
---
