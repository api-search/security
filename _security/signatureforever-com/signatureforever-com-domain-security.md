---
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: signatureforever.com
  spf: false
hosts:
- cert_expires: Feb 13 20:25:55 2027 GMT
  host: signatureforever.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Signature Forever Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Signature Forever, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Signature Forever
provider_slug: signatureforever-com
slug: signatureforever-com-domain-security
source_filename: signatureforever-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signatureforever.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:25:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: signatureforever.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signatureforever-com/security/signatureforever-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Email Signature
- Software-as-a-Service
- Templates
- Artificial Intelligence
- Team
---
