---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: skillsboard.sh
  spf: false
hosts:
- cert_expires: Feb 16 05:44:31 2027 GMT
  host: skillsboard.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: skillsboard-sh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for skillsboard-sh, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: skillsboard-sh
provider_slug: skillsboard-sh
slug: skillsboard-sh-domain-security
source_filename: skillsboard-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skillsboard.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:44:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: skillsboard.sh\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skillsboard-sh/security/skillsboard-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
