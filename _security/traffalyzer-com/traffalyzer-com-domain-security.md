---
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: traffalyzer.com
  spf: true
hosts:
- cert_expires: Feb  5 11:23:59 2027 GMT
  host: traffalyzer.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Traffalyzer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Traffalyzer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Traffalyzer
provider_slug: traffalyzer-com
slug: traffalyzer-com-domain-security
source_filename: traffalyzer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: traffalyzer.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 11:23:59 2027 GMT\n  hsts: false\ndomains:\n- domain: traffalyzer.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traffalyzer-com/security/traffalyzer-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SEO
- Artificial Intelligence
- Analytics
- Marketing
- Germany
---
