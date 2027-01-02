---
description: ''
domains:
- bimi: false
  caa:
  - 3 issue "amazon.com"
  - 2 issue "letsencrypt.org"
  - 0 issue "www.digicert.com"
  - 1 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: National Stock Exchange of India Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Stock Exchange of India, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: National Stock Exchange of India
provider_slug: nse-india-com
slug: nse-india-com-domain-security
source_filename: nse-india-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nseindia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nseindia.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 3 issue \"amazon.com\"\n  - 2 issue \"letsencrypt.org\"\n  - 0 issue \"www.digicert.com\"\n  - 1 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nse-india-com/security/nse-india-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Stock Exchange
- Capital Markets
- Securities
- Trading
- Derivatives
- India
- Financial Services
---
