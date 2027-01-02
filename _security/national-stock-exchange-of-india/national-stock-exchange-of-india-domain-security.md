---
description: ''
domains:
- bimi: false
  caa:
  - 3 issue "amazon.com"
  - 2 issue "letsencrypt.org"
  - 1 issue "pki.goog"
  - 0 issue "www.digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nseindia.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: May  6 23:59:59 2027 GMT
  host: www.nseindia.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: bricsonline.nseindia.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  6 23:59:59 2027 GMT
  host: eofs.nseindia.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: National Stock Exchange of India Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Stock Exchange of India, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: National Stock Exchange of India
provider_slug: national-stock-exchange-of-india
slug: national-stock-exchange-of-india-domain-security
source_filename: national-stock-exchange-of-india-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nseindia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: null\n- host: bricsonline.nseindia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: null\n- host: eofs.nseindia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nseindia.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 3 issue \"amazon.com\"\n  - 2 issue \"letsencrypt.org\"\n  - 1 issue \"pki.goog\"\n  - 0 issue \"www.digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-stock-exchange-of-india/security/national-stock-exchange-of-india-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Stock Exchange
- Capital Markets
- Market Data
- Trading
- Financial Services
- Securities
- India
- FIX Protocol
- Bonds
---
