---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: apozy.com
  spf: false
hosts:
- cert_expires: Jun 14 23:02:33 2027 GMT
  host: www.apozy.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apozy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apozy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Apozy
provider_slug: apozy
slug: apozy-domain-security
source_filename: apozy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apozy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 23:02:33 2027 GMT\n  hsts: false\ndomains:\n- domain: apozy.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apozy/security/apozy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Security
- Browser Security
- Phishing Protection
- Browser Isolation
- Y Combinator
---
