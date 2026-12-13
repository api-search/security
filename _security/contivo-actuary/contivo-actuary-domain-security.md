---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: supersubject.ai
  spf: false
hosts:
- cert_expires: Feb 26 13:12:07 2027 GMT
  host: contivo-actuary.supersubject.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Contivo Actuary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Contivo Actuary, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Contivo Actuary
provider_slug: contivo-actuary
slug: contivo-actuary-domain-security
source_filename: contivo-actuary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: contivo-actuary.supersubject.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 13:12:07 2027 GMT\n  hsts: false\ndomains:\n- domain: supersubject.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contivo-actuary/security/contivo-actuary-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Insurance
- Regulations
- Actuarial
- Knowledge Base
---
