---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: tryvon.nl
  spf: false
hosts:
- cert_expires: Jan  4 16:57:03 2027 GMT
  host: tryvon.nl
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tryvon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tryvon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Tryvon
provider_slug: tryvon-nl
slug: tryvon-nl-domain-security
source_filename: tryvon-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tryvon.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 16:57:03 2027 GMT\n  hsts: null\ndomains:\n- domain: tryvon.nl\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryvon-nl/security/tryvon-nl-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
