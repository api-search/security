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
  domain: hkam-group.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 15:26:23 2027 GMT
  host: hkam-group.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hong Kong Asia Medical Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hong Kong Asia Medical Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Hong Kong Asia Medical Group
provider_slug: hong-kong-asia-medical-group
slug: hong-kong-asia-medical-group-domain-security
source_filename: hong-kong-asia-medical-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hkam-group.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  1 15:26:23 2027 GMT\n  hsts: false\ndomains:\n- domain: hkam-group.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hong-kong-asia-medical-group/security/hong-kong-asia-medical-group-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- Healthcare
- Hospitals
- Cardiovascular
- Medical
- Asia
- Hong Kong
---
