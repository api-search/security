---
description: ''
domains:
- caa:
  - 0 issuewild ";"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: schaeffler.com
  spf: true
hosts:
- cert_expires: Jan  3 23:59:59 2027 GMT
  host: www.schaeffler.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Schaeffler Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Schaeffler Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Schaeffler Group
provider_slug: schaeffler-technology
slug: schaeffler-technology-domain-security
source_filename: schaeffler-technology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.schaeffler.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: schaeffler.com\n  dnssec: false\n  caa:\n  - 0 issuewild \";\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schaeffler-technology/security/schaeffler-technology-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Automotive
- Industrial
- Aerospace
- Motion Technology
---
