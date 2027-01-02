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
  domain: kindbody.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - google
  - hubspot
  - microsoft
  - slack
hosts:
- cert_expires: Feb  3 04:46:01 2027 GMT
  host: kindbody.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kindbody Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kindbody, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kindbody
provider_slug: kindbody
slug: kindbody-domain-security
source_filename: kindbody-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kindbody.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 04:46:01 2027 GMT\n  hsts: false\ndomains:\n- domain: kindbody.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - google\n  - hubspot\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kindbody/security/kindbody-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Femtech
- Women's Health
- Fertility
- IVF
- Family Building
- Reproductive Health
- Employer Benefits
- Healthcare Clinics
- Virtual Care
---
