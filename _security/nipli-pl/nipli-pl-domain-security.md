---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: nipli.pl
  spf: true
hosts:
- cert_expires: Jan 10 11:35:09 2027 GMT
  host: nipli.pl
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nipli Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nipli, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nipli
provider_slug: nipli-pl
slug: nipli-pl-domain-security
source_filename: nipli-pl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nipli.pl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 11:35:09 2027 GMT\n  hsts: false\ndomains:\n- domain: nipli.pl\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nipli-pl/security/nipli-pl-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Polish
- Business Data
- Finance
---
