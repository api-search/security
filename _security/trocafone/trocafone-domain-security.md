---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazontrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: trocafone.com.br
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  6 23:59:59 2027 GMT
  host: trocafone.com.br
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trocafone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trocafone, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Trocafone
provider_slug: trocafone
slug: trocafone-domain-security
source_filename: trocafone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trocafone.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: trocafone.com.br\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trocafone/security/trocafone-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- E-Commerce
- Refurbished Electronics
- Marketplace
- Mobile Devices
- Trade-In
- Consumer Electronics
- Brazil
---
