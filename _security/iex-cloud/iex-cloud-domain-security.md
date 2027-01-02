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
  dnssec_validated: false
  domain: iexcloud.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: iexapis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: iexcloud.io
  https: false
  https_record:
    present: false
- cert_expires: Feb 11 13:31:58 2027 GMT
  host: www.iexcloud.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: cloud.iexapis.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: IEX Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IEX Cloud, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: IEX Cloud
provider_slug: iex-cloud
slug: iex-cloud-domain-security
source_filename: iex-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: iexcloud.io\n  https_record:\n    present: false\n  https: false\n- host: www.iexcloud.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:31:58 2027 GMT\n  hsts: false\n- host: cloud.iexapis.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: iexcloud.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: iexapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iex-cloud/security/iex-cloud-domain-security.yml
summary_line: TLSv1.3
tags:
- Fintech
- Market Data
- Stocks
- Reference
- Historical
- Defunct
---
