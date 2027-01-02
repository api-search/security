---
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:security@cinapse.io"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: cinapse.io
  spf: true
hosts:
- cert_expires: Mar  6 23:07:33 2027 GMT
  host: cinapse.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cinapse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cinapse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cinapse
provider_slug: cinapse
slug: cinapse-domain-security
source_filename: cinapse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cinapse.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:07:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cinapse.io\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:security@cinapse.io\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cinapse/security/cinapse-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Film
- TV
- Scheduling
- Production
- Collaboration
- Company
---
