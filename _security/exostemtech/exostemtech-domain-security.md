---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: exostemtech.com
  spf: true
hosts:
- cert_expires: Jan 20 22:54:31 2027 GMT
  host: www.exostemtech.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Exostemtech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exostemtech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Exostemtech
provider_slug: exostemtech
slug: exostemtech-domain-security
source_filename: exostemtech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.exostemtech.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 22:54:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: exostemtech.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exostemtech/security/exostemtech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Biotechnology
- Exosomes
- Therapeutics
- South Korea
- Healthcare
---
