---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: helixdi.com
  spf: true
hosts:
- cert_expires: Mar  9 13:34:21 2027 GMT
  host: helixdi.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Helix Digital Infrastructure Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Helix Digital Infrastructure, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Helix Digital Infrastructure
provider_slug: helixdi
slug: helixdi-domain-security
source_filename: helixdi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: helixdi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 13:34:21 2027 GMT\n  hsts: false\ndomains:\n- domain: helixdi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/helixdi/security/helixdi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Infrastructure
- Artificial Intelligence
- Data Center
- Power
---
