---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: seomely.com
  spf: false
hosts:
- cert_expires: Jan 12 14:53:22 2027 GMT
  host: seomely.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: seomely-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for seomely-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: seomely-com
provider_slug: seomely-com
slug: seomely-com-domain-security
source_filename: seomely-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seomely.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 14:53:22 2027 GMT\n  hsts: null\ndomains:\n- domain: seomely.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seomely-com/security/seomely-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
