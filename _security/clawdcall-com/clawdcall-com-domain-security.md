---
api_specs:
- filename: clawdcall-com-cc-api-openapi.yml
  format: yaml
  label: ClawdCall Cc API
  slug: clawdcall-com-cc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawdcall-com/openapi/clawdcall-com-cc-api-openapi.yml
- filename: clawdcall-com-external-api-openapi.yml
  format: yaml
  label: ClawdCall External API
  slug: clawdcall-com-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawdcall-com/openapi/clawdcall-com-external-api-openapi.yml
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
  domain: clawdcall.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: clawdcall.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: api.clawdcall.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ClawdCall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClawdCall, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ClawdCall
provider_slug: clawdcall-com
slug: clawdcall-com-domain-security
source_filename: clawdcall-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clawdcall.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.clawdcall.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: clawdcall.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clawdcall-com/security/clawdcall-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Voice
- Automation
- Agents
- Telephony
---
