---
api_specs:
- filename: smartledmessenger-com-openapi-generated.yml
  format: yaml
  label: Smart Led Messenger API
  slug: smartledmessenger-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartledmessenger-com/openapi/_ae-authored/smartledmessenger-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smartledmessenger.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 24 12:56:46 2027 GMT
  host: smartledmessenger.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 12:56:46 2027 GMT
  host: www.smartledmessenger.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Smart Led Messenger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smart Led Messenger, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Smart Led Messenger
provider_slug: smartledmessenger-com
slug: smartledmessenger-com-domain-security
source_filename: smartledmessenger-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartledmessenger.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 12:56:46 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: www.smartledmessenger.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 12:56:46 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: smartledmessenger.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartledmessenger-com/security/smartledmessenger-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- IoT
- LED
- Home Automation
- French
---
