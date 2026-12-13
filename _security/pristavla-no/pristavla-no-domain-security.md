---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pristavla.no
  spf: true
hosts:
- cert_expires: Feb 17 08:34:59 2027 GMT
  host: pristavla.no
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Datamynt AS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datamynt AS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Datamynt AS
provider_slug: pristavla-no
slug: pristavla-no-domain-security
source_filename: pristavla-no-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pristavla.no\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:34:59 2027 GMT\n  hsts: false\ndomains:\n- domain: pristavla.no\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pristavla-no/security/pristavla-no-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Data
- Norway
- Prices
- Energy
---
