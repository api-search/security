---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: schedule-sensor.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 15:37:27 2027 GMT
  host: schedule-sensor.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 16:44:14 2027 GMT
  host: www.schedule-sensor.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Schedule Sensor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Schedule Sensor, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Schedule Sensor
provider_slug: schedule-sensor-com
slug: schedule-sensor-com-domain-security
source_filename: schedule-sensor-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: schedule-sensor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:37:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.schedule-sensor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:44:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: schedule-sensor.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schedule-sensor-com/security/schedule-sensor-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Scheduling
- Automation
- Notification
- Japanese
- Software-as-a-Service
---
