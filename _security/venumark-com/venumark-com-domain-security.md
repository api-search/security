---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: venumark.com
  spf: true
hosts:
- cert_expires: Dec 27 13:43:00 2026 GMT
  host: venumark.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: venumark-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for venumark-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: venumark-com
provider_slug: venumark-com
slug: venumark-com-domain-security
source_filename: venumark-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: venumark.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 13:43:00 2026 GMT\n  hsts: null\ndomains:\n- domain: venumark.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/venumark-com/security/venumark-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
