---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: gs-labs.com
  spf: true
hosts:
- cert_expires: Jan 14 08:43:05 2027 GMT
  host: gs-labs.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GS Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GS Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: GS Labs
provider_slug: gs-labs
slug: gs-labs-domain-security
source_filename: gs-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gs-labs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 08:43:05 2027 GMT\n  hsts: false\ndomains:\n- domain: gs-labs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gs-labs/security/gs-labs-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
