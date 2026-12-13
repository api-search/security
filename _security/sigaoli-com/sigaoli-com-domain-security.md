---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sigaoli.com
  spf: true
hosts:
- cert_expires: Dec 30 15:45:19 2026 GMT
  host: sigaoli.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sigao Li Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sigao Li, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Sigao Li
provider_slug: sigaoli-com
slug: sigaoli-com-domain-security
source_filename: sigaoli-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sigaoli.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 15:45:19 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sigaoli.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sigaoli-com/security/sigaoli-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
