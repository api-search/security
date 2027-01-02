---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: cbthera.com
  spf: true
hosts:
- cert_expires: Feb 10 06:20:42 2027 GMT
  host: www.cbthera.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CB Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CB Therapeutics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CB Therapeutics
provider_slug: cb-therapeutics
slug: cb-therapeutics-domain-security
source_filename: cb-therapeutics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cbthera.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:20:42 2027 GMT\n  hsts: false\ndomains:\n- domain: cbthera.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cb-therapeutics/security/cb-therapeutics-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Synthetic Biology
- Artificial Intelligence
- Therapeutics
- Biotechnology
---
