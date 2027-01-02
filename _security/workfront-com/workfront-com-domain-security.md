---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: workfront.com
  spf: true
hosts:
- cert_expires: May 20 23:59:59 2027 GMT
  host: workfront.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Workfront Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workfront, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Workfront
provider_slug: workfront-com
slug: workfront-com-domain-security
source_filename: workfront-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workfront.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: workfront.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workfront-com/security/workfront-com-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
---
