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
  domain: wabco-holdings.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wabco-solutioncentre.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.wabco-holdings.com
  https: false
  https_record:
    present: false
- cert_expires: Jan 28 14:03:05 2027 GMT
  host: wabco-solutioncentre.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.wabco.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WABCO Holdings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WABCO Holdings, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: WABCO Holdings
provider_slug: wabco-holdings
slug: wabco-holdings-domain-security
source_filename: wabco-holdings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wabco-holdings.com\n  https_record:\n    present: false\n  https: false\n- host: wabco-solutioncentre.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:03:05 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: api.wabco.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: wabco-holdings.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wabco-solutioncentre.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wabco-holdings/security/wabco-holdings-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Commercial Vehicles
- Fleet Management
- Telematics
- Safety Systems
- Transportation
- Fortune 1000
---
