---
api_specs:
- filename: easysendsms-com-openapi.yml
  format: yaml
  label: EasySendSMS REST API
  slug: rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easysendsms-com/openapi/easysendsms-com-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: easysendsms.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
hosts:
- cert_expires: Feb 25 02:12:20 2027 GMT
  host: www.easysendsms.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EasySendSMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EasySendSMS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EasySendSMS
provider_slug: easysendsms-com
slug: easysendsms-com-domain-security
source_filename: easysendsms-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.easysendsms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 25 02:12:20 2027 GMT\n  hsts: false\ndomains:\n- domain: easysendsms.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/easysendsms-com/security/easysendsms-com-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- SMS
- Messaging
- Bulk
- Communications
- Company
---
