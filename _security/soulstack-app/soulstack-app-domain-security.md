---
description: ''
domains:
- caa:
  - 0b7676eae645bc61.vercel-dns-017.com.
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: soulstack.app
  spf: true
hosts:
- cert_expires: Feb 18 00:20:41 2027 GMT
  host: soulstack.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SoulStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SoulStack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: SoulStack
provider_slug: soulstack-app
slug: soulstack-app-domain-security
source_filename: soulstack-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soulstack.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:20:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: soulstack.app\n  dnssec: true\n  caa:\n  - 0b7676eae645bc61.vercel-dns-017.com.\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soulstack-app/security/soulstack-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Software-as-a-Service
- Dashboards
- Analytics
- Fintech
- Startups
---
