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
  domain: evo-security.com
  spf: true
hosts:
- cert_expires: Jan 13 02:34:39 2027 GMT
  host: evo-security.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EVO Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EVO Security, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EVO Security
provider_slug: evo-security
slug: evo-security-domain-security
source_filename: evo-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: evo-security.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 02:34:39 2027 GMT\n  hsts: false\ndomains:\n- domain: evo-security.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evo-security/security/evo-security-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Security
- Vehicle Recovery
- Investigations
- Finance
---
