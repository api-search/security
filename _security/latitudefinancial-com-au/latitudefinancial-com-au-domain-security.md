---
description: ''
domains:
- caa:
  - 0 issue "Digicert.com"
  - 0 iodef "mailto:domain.admin@latitudefinancial.com"
  - 0 issuewild "Digicert.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "comodoca.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: latitudefinancial.com.au
  spf: true
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: latitudefinancial.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Latitudefinancial Com Au Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Latitudefinancial Com Au, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Latitudefinancial Com Au
provider_slug: latitudefinancial-com-au
slug: latitudefinancial-com-au-domain-security
source_filename: latitudefinancial-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: latitudefinancial.com.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: latitudefinancial.com.au\n  dnssec: false\n  caa:\n  - 0 issue \"Digicert.com\"\n  - 0 iodef \"mailto:domain.admin@latitudefinancial.com\"\n  - 0 issuewild \"Digicert.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/latitudefinancial-com-au/security/latitudefinancial-com-au-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
