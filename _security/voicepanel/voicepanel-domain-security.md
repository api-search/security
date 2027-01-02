---
api_specs:
- filename: voicepanel-account-api-openapi.yml
  format: yaml
  label: Voicepanel Account API
  slug: voicepanel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-account-api-openapi.yml
- filename: voicepanel-distributions-api-openapi.yml
  format: yaml
  label: Voicepanel Distributions API
  slug: voicepanel-distributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-distributions-api-openapi.yml
- filename: voicepanel-responses-api-openapi.yml
  format: yaml
  label: Voicepanel Responses API
  slug: voicepanel-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-responses-api-openapi.yml
- filename: voicepanel-stimuli-api-openapi.yml
  format: yaml
  label: Voicepanel Stimuli API
  slug: voicepanel-stimuli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-stimuli-api-openapi.yml
- filename: voicepanel-studies-api-openapi.yml
  format: yaml
  label: Voicepanel Studies API
  slug: voicepanel-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-studies-api-openapi.yml
- filename: voicepanel-webhooks-api-openapi.yml
  format: yaml
  label: Voicepanel Webhooks API
  slug: voicepanel-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: voicepanel.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 02:34:55 2027 GMT
  host: voicepanel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Voicepanel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Voicepanel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Voicepanel
provider_slug: voicepanel
slug: voicepanel-domain-security
source_filename: voicepanel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voicepanel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 02:34:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: voicepanel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voicepanel/security/voicepanel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- User Research
- Market Research
- Surveys
- Voice
- Artificial Intelligence
- MCP
- Webhook
---
