---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:kontakt@rechnungslotse.de"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: rechnungslotse.de
  spf: true
hosts:
- cert_expires: Feb 18 23:41:13 2027 GMT
  host: rechnungslotse.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rechnungslotse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rechnungslotse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rechnungslotse
provider_slug: rechnungslotse-de
slug: rechnungslotse-de-domain-security
source_filename: rechnungslotse-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rechnungslotse.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:41:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rechnungslotse.de\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:kontakt@rechnungslotse.de\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rechnungslotse-de/security/rechnungslotse-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Invoicing
- Germany
- Software-as-a-Service
---
