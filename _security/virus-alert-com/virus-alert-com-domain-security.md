---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: virus-alert.com
  spf: false
hosts:
- cert_expires: Jan 25 06:32:42 2027 GMT
  host: virus-alert.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: virus-alert-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for virus-alert-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: virus-alert-com
provider_slug: virus-alert-com
slug: virus-alert-com-domain-security
source_filename: virus-alert-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: virus-alert.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 06:32:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: virus-alert.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/virus-alert-com/security/virus-alert-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
