---
description: ''
domains:
- bimi: false
  caa:
  - 0b7676eae645bc61.vercel-dns-017.com.
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: soulstack.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 00:20:41 2027 GMT
  host: soulstack.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 21:18:22 2027 GMT
  host: www.soulstack.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SoulStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SoulStack, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: SoulStack
provider_slug: soulstack-app
slug: soulstack-app-domain-security
source_filename: soulstack-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soulstack.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:20:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.soulstack.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 21:18:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: soulstack.app\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0b7676eae645bc61.vercel-dns-017.com.\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soulstack-app/security/soulstack-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Software-as-a-Service
- Dashboards
- Analytics
- Fintech
- Startups
---
