---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sitevitals.co.uk
  spf: true
hosts:
- cert_expires: Feb  7 00:29:11 2027 GMT
  host: sitevitals.co.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SiteVitals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SiteVitals, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SiteVitals
provider_slug: sitevitals-co-uk
slug: sitevitals-co-uk-domain-security
source_filename: sitevitals-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sitevitals.co.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 00:29:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sitevitals.co.uk\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sitevitals-co-uk/security/sitevitals-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Monitoring
- Websites
- SEO
- Performance
- Security
---
