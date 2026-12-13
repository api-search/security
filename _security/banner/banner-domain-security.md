---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: banners.com
  spf: true
hosts:
- cert_expires: Jan 13 15:26:41 2027 GMT
  host: www.banners.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Banner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Banner, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Banner
provider_slug: banner
slug: banner-domain-security
source_filename: banner-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.banners.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 15:26:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: banners.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/banner/security/banner-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
