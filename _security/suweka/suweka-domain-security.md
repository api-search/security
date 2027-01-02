---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: suweka.com
  spf: true
hosts:
- cert_expires: Mar  7 12:26:12 2027 GMT
  host: suweka.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Suweka Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Suweka, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Suweka
provider_slug: suweka
slug: suweka-domain-security
source_filename: suweka-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: suweka.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:26:12 2027 GMT\n  hsts: false\ndomains:\n- domain: suweka.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suweka/security/suweka-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- E-Commerce
- Web Development
- Kenya
- Digital Agency
---
