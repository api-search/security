---
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:caa-fk83z@dacadoo.com"
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: dacadoo.com
  spf: true
hosts:
- cert_expires: Jan 20 08:47:50 2027 GMT
  host: www.dacadoo.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dacadoo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dacadoo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dacadoo
provider_slug: dacadoo
slug: dacadoo-domain-security
source_filename: dacadoo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dacadoo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 08:47:50 2027 GMT\n  hsts: null\ndomains:\n- domain: dacadoo.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:caa-fk83z@dacadoo.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dacadoo/security/dacadoo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Health
- Wellness
- Digital Health
- Platform
---
