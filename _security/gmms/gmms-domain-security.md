---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: gmms.net
  spf: true
hosts:
- cert_expires: Feb 28 03:45:54 2027 GMT
  host: www.gmms.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GMMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GMMS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: GMMS
provider_slug: gmms
slug: gmms-domain-security
source_filename: gmms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gmms.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:45:54 2027 GMT\n  hsts: false\ndomains:\n- domain: gmms.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gmms/security/gmms-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
