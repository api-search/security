---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: forgeglobal.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: heirloomcarbon.com
  spf: true
hosts:
- cert_expires: Feb 16 05:16:56 2027 GMT
  host: forgeglobal.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  5 10:31:39 2027 GMT
  host: www.heirloomcarbon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Heirloom Carbon Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Heirloom Carbon Technologies, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Heirloom Carbon Technologies
provider_slug: heirloom-carbon-technologies
slug: heirloom-carbon-technologies-domain-security
source_filename: heirloom-carbon-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forgeglobal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:16:56 2027 GMT\n  hsts: null\n- host: www.heirloomcarbon.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 10:31:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: forgeglobal.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n- domain: heirloomcarbon.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heirloom-carbon-technologies/security/heirloom-carbon-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
