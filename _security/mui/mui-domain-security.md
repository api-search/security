---
description: ''
domains:
- caa:
  - 128 issue "letsencrypt.org"
  - 128 issuewild "letsencrypt.org"
  - 128 iodef "mailto:security@mui.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: mui.com
  spf: true
hosts:
- cert_expires: Mar  9 05:26:21 2027 GMT
  host: mui.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MUI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MUI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MUI
provider_slug: mui
slug: mui-domain-security
source_filename: mui-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mui.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 05:26:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mui.com\n  dnssec: false\n  caa:\n  - 128 issue \"letsencrypt.org\"\n  - 128 issuewild \"letsencrypt.org\"\n  - 128 iodef \"mailto:security@mui.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mui/security/mui-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- UI
- React
- Component Library
- Material Design
- Open Source
---
