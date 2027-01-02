---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: true
  domain: go.jp
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  2 04:17:32 2027 GMT
  host: www.cao.go.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Office for Promotion of Regional Revitalization, Cabinet Office of Japan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Office for Promotion of Regional Revitalization, Cabinet Office of Japan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Office for Promotion of Regional Revitalization, Cabinet Office of Japan
provider_slug: kantei-go-jp
slug: kantei-go-jp-domain-security
source_filename: kantei-go-jp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cao.go.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 04:17:32 2027 GMT\n  hsts: false\ndomains:\n- domain: go.jp\n  dnssec: false\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kantei-go-jp/security/kantei-go-jp-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Government
- Japan
- Regional Revitalization
- Cabinet Office
---
