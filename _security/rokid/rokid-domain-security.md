---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rokid.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Feb  3 08:30:20 2027 GMT
  host: www.rokid.com
  hsts: true
  hsts_max_age: 5184000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: x-docs.rokid.com
  https: false
  https_record:
    present: false
- host: api.rokid.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rokid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rokid, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rokid
provider_slug: rokid
slug: rokid-domain-security
source_filename: rokid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rokid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 08:30:20 2027 GMT\n  hsts: true\n  hsts_max_age: 5184000\n- host: x-docs.rokid.com\n  https_record:\n    present: false\n  https: false\n- host: api.rokid.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: rokid.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rokid/security/rokid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Smart Glasses
- Augmented Reality
- Wearables
- Artificial Intelligence
- Spatial Computing
- Device Management
- Consumer Electronics
- Voice
- Enterprise
- Hardware
- Agents
---
