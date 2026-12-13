---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: xtracticle.com
  spf: false
hosts:
- cert_expires: Jan  4 08:43:19 2027 GMT
  host: xtracticle.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Xtracticle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xtracticle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Xtracticle
provider_slug: xtracticle-com
slug: xtracticle-com-domain-security
source_filename: xtracticle-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xtracticle.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 08:43:19 2027 GMT\n  hsts: false\ndomains:\n- domain: xtracticle.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xtracticle-com/security/xtracticle-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data Extraction
- Social Media
- PDF Generation
- Markdown
- Chrome Extension
---
