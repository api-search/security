---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: everloved.com
  spf: true
hosts:
- cert_expires: Jan 17 12:31:21 2027 GMT
  host: everloved.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ever Loved Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ever Loved, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ever Loved
provider_slug: ever-loved
slug: ever-loved-domain-security
source_filename: ever-loved-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: everloved.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 12:31:21 2027 GMT\n  hsts: false\ndomains:\n- domain: everloved.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ever-loved/security/ever-loved-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Funerals
- Memorials
- Fundraising
- Consumer
- End of Life Planning
---
