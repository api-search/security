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
  domain: aperiatech.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Feb 13 21:47:35 2027 GMT
  host: aperiatech.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 01:39:38 2027 GMT
  host: haloconnect.aperiatech.com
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
name: Aperiatechnologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aperiatechnologies, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Aperiatechnologies
provider_slug: aperiatechnologies
slug: aperiatechnologies-domain-security
source_filename: aperiatechnologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aperiatech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:47:35 2027 GMT\n  hsts: false\n- host: haloconnect.aperiatech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 01:39:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: aperiatech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aperiatechnologies/security/aperiatechnologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IoT
- Fleet Management
- Tire Inflation
- Transportation
- Safety
- Company
- Tire Management
- Telematics
- Trucking
- Automatic Tire Inflation
- Predictive Maintenance
- Connected Vehicles
---
