---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: pzu.pl
  spf: true
hosts:
- cert_expires: Jan 22 07:31:31 2027 GMT
  host: pzu.pl
  hsts: true
  hsts_max_age: 604800
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PZU Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PZU, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PZU
provider_slug: pzu
slug: pzu-domain-security
source_filename: pzu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pzu.pl\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 22 07:31:31 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: pzu.pl\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pzu/security/pzu-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Insurance
- Financial Services
- Poland
- Life Insurance
- Pensions
---
