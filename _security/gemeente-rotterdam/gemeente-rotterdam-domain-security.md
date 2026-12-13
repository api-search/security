---
description: ''
domains:
- caa:
  - 0 issue "certsign.ro"
  - 0 issue "sectigo.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: rotterdam.nl
  spf: true
hosts:
- cert_expires: May 28 23:59:59 2027 GMT
  host: www.rotterdam.nl
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gemeente Rotterdam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gemeente Rotterdam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Gemeente Rotterdam
provider_slug: gemeente-rotterdam
slug: gemeente-rotterdam-domain-security
source_filename: gemeente-rotterdam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rotterdam.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rotterdam.nl\n  dnssec: true\n  caa:\n  - 0 issue \"certsign.ro\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gemeente-rotterdam/security/gemeente-rotterdam-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Government
- Municipality
- Netherlands
- Public Services
- Rotterdam
---
