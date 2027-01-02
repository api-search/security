---
description: ''
domains:
- bimi: false
  caa:
  - mobike.com.cdn.dnsv1.com.
  - 0wxlz2ty.sched.sma.tdnsstic1.cn.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: mobike.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
hosts:
- cert_expires: May  2 07:40:08 2027 GMT
  host: www.mobike.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: mobike Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mobike, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: mobike
provider_slug: mobike
slug: mobike-domain-security
source_filename: mobike-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mobike.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  2 07:40:08 2027 GMT\n  hsts: false\ndomains:\n- domain: mobike.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - mobike.com.cdn.dnsv1.com.\n  - 0wxlz2ty.sched.sma.tdnsstic1.cn.\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mobike/security/mobike-domain-security.yml
summary_line: TLSv1.2 · DNSSEC
tags:
- Company
- Transportation
- Mobility
- Bike Sharing
- Micromobility
- China
---
