---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: propshop.com
  spf: true
hosts:
- cert_expires: Dec 29 04:40:54 2026 GMT
  host: www.propshop.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Propshop Real Estate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Propshop Real Estate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Propshop Real Estate
provider_slug: propshop-real-estate
slug: propshop-real-estate-domain-security
source_filename: propshop-real-estate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.propshop.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 04:40:54 2026 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: propshop.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propshop-real-estate/security/propshop-real-estate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
