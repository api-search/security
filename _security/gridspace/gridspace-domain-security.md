---
api_specs:
- filename: gridspace-conversations-api-openapi.yml
  format: yaml
  label: Gridspace Conversations API
  slug: gridspace-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridspace/openapi/gridspace-conversations-api-openapi.yml
- filename: gridspace-check-deprecation-api-openapi.yml
  format: yaml
  label: Gridspace Check Deprecation API
  slug: gridspace-check-deprecation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridspace/openapi/gridspace-check-deprecation-api-openapi.yml
- filename: gridspace-sms-api-openapi.yml
  format: yaml
  label: Gridspace SMS API
  slug: gridspace-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridspace/openapi/gridspace-sms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: goguava.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb  3 16:52:17 2027 GMT
  host: goguava.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.goguava.ai
  https: false
  https_record:
    present: false
- cert_expires: Feb  1 03:25:35 2027 GMT
  host: app.goguava.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gridspace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gridspace, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Gridspace
provider_slug: gridspace
slug: gridspace-domain-security
source_filename: gridspace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: goguava.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 16:52:17 2027 GMT\n  hsts: false\n- host: api.goguava.ai\n  https_record:\n    present: false\n  https: false\n- host: app.goguava.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:25:35 2027 GMT\n  hsts: null\ndomains:\n- domain: goguava.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gridspace/security/gridspace-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Voice AI
- Conversational AI
- Voice Agents
- Speech Recognition
- Telephony
- SMS
- Contact Center
- Regulated Industries
- Healthcare
---
