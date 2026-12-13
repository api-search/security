---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: fubufood.com
  spf: false
hosts:
- cert_expires: Dec 31 10:59:09 2026 GMT
  host: fubufood.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fubufood Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fubufood, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fubufood
provider_slug: fubufood
slug: fubufood-domain-security
source_filename: fubufood-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fubufood.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 10:59:09 2026 GMT\n  hsts: false\ndomains:\n- domain: fubufood.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fubufood/security/fubufood-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
