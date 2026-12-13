---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sellerprofitdoctor.com
  spf: true
hosts:
- cert_expires: Jan 11 03:37:26 2027 GMT
  host: sellerprofitdoctor.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Seller Profit Doctor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Seller Profit Doctor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Seller Profit Doctor
provider_slug: sellerprofitdoctor-com
slug: sellerprofitdoctor-com-domain-security
source_filename: sellerprofitdoctor-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sellerprofitdoctor.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 03:37:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sellerprofitdoctor.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sellerprofitdoctor-com/security/sellerprofitdoctor-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Commerce
- Profitability
- Analytics
- Shopify
- Etsy
- Amazon
---
