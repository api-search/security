---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: gadgetspace.tech
  spf: false
hosts:
- cert_expires: Feb  8 08:37:36 2027 GMT
  host: gadgetspace.tech
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gadgetspace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gadgetspace, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Gadgetspace
provider_slug: gadgetspace
slug: gadgetspace-domain-security
source_filename: gadgetspace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gadgetspace.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 08:37:36 2027 GMT\n  hsts: false\ndomains:\n- domain: gadgetspace.tech\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gadgetspace/security/gadgetspace-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
