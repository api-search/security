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
  domain: lggs.tech
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: lggs.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  1 08:22:04 2027 GMT
  host: api.lggs.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Beijinginstituteoftechnologygenshutechnology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beijinginstituteoftechnologygenshutechnology, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Beijinginstituteoftechnologygenshutechnology
provider_slug: beijinginstituteoftechnologygenshutechnology
slug: beijinginstituteoftechnologygenshutechnology-domain-security
source_filename: beijinginstituteoftechnologygenshutechnology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lggs.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: false\n- host: api.lggs.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 08:22:04 2027 GMT\n  hsts: false\ndomains:\n- domain: lggs.tech\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beijinginstituteoftechnologygenshutechnology/security/beijinginstituteoftechnologygenshutechnology-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- Aerospace
- Biomedical
- Cold Chain
- Education
---
