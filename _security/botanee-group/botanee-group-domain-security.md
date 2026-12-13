---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: botanee.com.cn
  spf: false
hosts:
- cert_expires: May 28 23:59:59 2027 GMT
  host: en.botanee.com.cn
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Botanee Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Botanee Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Botanee Group
provider_slug: botanee-group
slug: botanee-group-domain-security
source_filename: botanee-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: en.botanee.com.cn\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: botanee.com.cn\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/botanee-group/security/botanee-group-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
