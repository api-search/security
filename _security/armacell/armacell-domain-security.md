---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: armacell.com
  spf: true
hosts:
- cert_expires: Feb 10 15:11:16 2027 GMT
  host: www.armacell.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Armacell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Armacell, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Armacell
provider_slug: armacell
slug: armacell-domain-security
source_filename: armacell-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.armacell.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:11:16 2027 GMT\n  hsts: null\ndomains:\n- domain: armacell.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/armacell/security/armacell-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Insulation
- Manufacturing
- Building Materials
- Energy Efficiency
- Foam
- Industrial
---
