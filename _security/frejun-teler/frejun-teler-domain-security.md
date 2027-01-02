---
api_specs:
- filename: frejun-teler-events-api-openapi.yml
  format: yaml
  label: FreJun Teler Events API
  slug: frejun-teler-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frejun-teler/openapi/frejun-teler-events-api-openapi.yml
- filename: frejun-teler-secrets-api-openapi.yml
  format: yaml
  label: FreJun Teler Secrets API
  slug: frejun-teler-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frejun-teler/openapi/frejun-teler-secrets-api-openapi.yml
- filename: frejun-teler-sip-calls-api-openapi.yml
  format: yaml
  label: FreJun Teler SIP / Calls API
  slug: frejun-teler-sip-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frejun-teler/openapi/frejun-teler-sip-calls-api-openapi.yml
- filename: frejun-teler-sip-ip-access-control-lists-api-openapi.yml
  format: yaml
  label: FreJun Teler SIP / IP Access Control Lists API
  slug: frejun-teler-sip-ip-access-control-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frejun-teler/openapi/frejun-teler-sip-ip-access-control-lists-api-openapi.yml
- filename: frejun-teler-sip-trunks-api-openapi.yml
  format: yaml
  label: FreJun Teler SIP / Trunks API
  slug: frejun-teler-sip-trunks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frejun-teler/openapi/frejun-teler-sip-trunks-api-openapi.yml
- filename: frejun-teler-utilities-api-openapi.yml
  format: yaml
  label: FreJun Teler Utilities API
  slug: frejun-teler-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frejun-teler/openapi/frejun-teler-utilities-api-openapi.yml
- filename: frejun-teler-virtual-numbers-api-openapi.yml
  format: yaml
  label: FreJun Teler Virtual Numbers API
  slug: frejun-teler-virtual-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frejun-teler/openapi/frejun-teler-virtual-numbers-api-openapi.yml
- filename: frejun-teler-voice-apps-api-openapi.yml
  format: yaml
  label: FreJun Teler Voice / Apps API
  slug: frejun-teler-voice-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frejun-teler/openapi/frejun-teler-voice-apps-api-openapi.yml
- filename: frejun-teler-voice-call-controls-api-openapi.yml
  format: yaml
  label: FreJun Teler Voice / Call Controls API
  slug: frejun-teler-voice-call-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frejun-teler/openapi/frejun-teler-voice-call-controls-api-openapi.yml
- filename: frejun-teler-voice-calls-api-openapi.yml
  format: yaml
  label: FreJun Teler Voice / Calls API
  slug: frejun-teler-voice-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frejun-teler/openapi/frejun-teler-voice-calls-api-openapi.yml
- filename: frejun-teler-voice-calls-legacy-api-openapi.yml
  format: yaml
  label: FreJun Teler Voice / Calls (legacy) API
  slug: frejun-teler-voice-calls-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frejun-teler/openapi/frejun-teler-voice-calls-legacy-api-openapi.yml
- filename: frejun-teler-voice-operations-api-openapi.yml
  format: yaml
  label: FreJun Teler Voice / Operations API
  slug: frejun-teler-voice-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frejun-teler/openapi/frejun-teler-voice-operations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: frejun.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: frejun.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - hubspot
  - microsoft
  - twilio
hosts:
- cert_expires: Feb 13 23:56:50 2027 GMT
  host: www.frejun.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 05:43:21 2027 GMT
  host: frejun.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 12:52:09 2027 GMT
  host: api.frejun.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FreJun Teler Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FreJun Teler, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FreJun Teler
provider_slug: frejun-teler
slug: frejun-teler-domain-security
source_filename: frejun-teler-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.frejun.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:56:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: frejun.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:43:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.frejun.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:52:09 2027 GMT\n  hsts: null\ndomains:\n- domain: frejun.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: frejun.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/frejun-teler/security/frejun-teler-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- programmable voice API
- voice AI infrastructure
- CPaaS
- SIP Trunking
- telephony API
- real-time media streaming
- WebSocket audio
- Call Automation
- conversational AI infrastructure
---
