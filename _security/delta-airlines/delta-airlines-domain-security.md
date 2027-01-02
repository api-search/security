---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: delta.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
hosts:
- cert_expires: May 21 23:59:59 2027 GMT
  host: www.delta.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: apiportal.delta.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Delta Airlines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Delta Airlines, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Delta Airlines
provider_slug: delta-airlines
slug: delta-airlines-domain-security
source_filename: delta-airlines-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.delta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 23:59:59 2027 GMT\n  hsts: false\n- host: apiportal.delta.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: delta.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/delta-airlines/security/delta-airlines-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Air Travel
- Airlines
- Aviation
- Booking
- Flights
- NDC
- Travel
---
