---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2027-01-01'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wfq2020.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 24 09:51:23 2027 GMT
  host: wfq2020.com
  hsts: true
  hsts_max_age: 180
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Weifengqi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weifengqi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Weifengqi
provider_slug: weifengqi
slug: weifengqi-domain-security
source_filename: weifengqi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2027-01-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wfq2020.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 09:51:23 2027 GMT\n  hsts: true\n  hsts_max_age: 180\ndomains:\n- domain: wfq2020.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2027-01-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weifengqi/security/weifengqi-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
