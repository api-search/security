---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: numeum.fr
  spf: true
hosts:
- cert_expires: Jan  4 21:03:38 2027 GMT
  host: numeum.fr
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Numeum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Numeum, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Numeum
provider_slug: numeum
slug: numeum-domain-security
source_filename: numeum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: numeum.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 21:03:38 2027 GMT\n  hsts: false\ndomains:\n- domain: numeum.fr\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/numeum/security/numeum-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Trade Association
- Digital Industry
- France
- Policy
- Software Industry
---
