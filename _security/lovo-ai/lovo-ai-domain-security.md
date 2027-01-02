---
api_specs:
- filename: lovo-ai-speakers-api-openapi.yml
  format: yaml
  label: LOVO AI Speakers API
  slug: lovo-ai-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lovo-ai/openapi/lovo-ai-speakers-api-openapi.yml
- filename: lovo-ai-teams-api-openapi.yml
  format: yaml
  label: LOVO AI Teams API
  slug: lovo-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lovo-ai/openapi/lovo-ai-teams-api-openapi.yml
- filename: lovo-ai-text-to-speech-api-openapi.yml
  format: yaml
  label: LOVO AI Text-to-Speech API
  slug: lovo-ai-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lovo-ai/openapi/lovo-ai-text-to-speech-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lovo.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar 13 14:29:20 2027 GMT
  host: lovo.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 11:33:47 2027 GMT
  host: docs.genny.lovo.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.genny.lovo.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1130)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LOVO AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LOVO AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LOVO AI
provider_slug: lovo-ai
slug: lovo-ai-domain-security
source_filename: lovo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lovo.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 14:29:20 2027 GMT\n  hsts: null\n- host: docs.genny.lovo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 11:33:47 2027 GMT\n  hsts: null\n- host: api.genny.lovo.ai\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: lovo.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n\
  \  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lovo-ai/security/lovo-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Text-to-Speech
- Voice Generation
- Voice Cloning
- Speech Synthesis
- Voiceover
---
