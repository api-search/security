---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: mareatx.com
  spf: true
hosts:
- cert_expires: Jan 19 18:15:32 2027 GMT
  host: www.mareatx.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Marea Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Marea, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Marea
provider_slug: marea
slug: marea-domain-security
source_filename: marea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mareatx.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 18:15:32 2027 GMT\n  hsts: null\ndomains:\n- domain: mareatx.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marea/security/marea-domain-security.yml
summary_line: TLSv1.3
tags:
- Biotechnology
- Therapeutics
- Clinical Trials
- Cardiometabolic
- San Francisco
---
