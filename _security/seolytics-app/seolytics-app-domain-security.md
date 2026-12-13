---
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: seolytics.app
  spf: true
hosts:
- cert_expires: Jan  5 10:40:15 2027 GMT
  host: seolytics.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: seolytics-app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for seolytics-app, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: seolytics-app
provider_slug: seolytics-app
slug: seolytics-app-domain-security
source_filename: seolytics-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seolytics.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 10:40:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: seolytics.app\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seolytics-app/security/seolytics-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- SEO
- AI Search
- Website Audit
- Keyword Research
- Rank Tracking
- Developer Tools
---
