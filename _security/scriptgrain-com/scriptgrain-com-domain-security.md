---
api_specs:
- filename: scriptgrain-com-billing-api-openapi.yml
  format: yaml
  label: ScriptGrain Billing API
  slug: scriptgrain-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-billing-api-openapi.yml
- filename: scriptgrain-com-brand-voice-api-openapi.yml
  format: yaml
  label: ScriptGrain Brand voice API
  slug: scriptgrain-com-brand-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-brand-voice-api-openapi.yml
- filename: scriptgrain-com-brief-templates-api-openapi.yml
  format: yaml
  label: ScriptGrain Brief templates API
  slug: scriptgrain-com-brief-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-brief-templates-api-openapi.yml
- filename: scriptgrain-com-companies-api-openapi.yml
  format: yaml
  label: ScriptGrain Companies API
  slug: scriptgrain-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-companies-api-openapi.yml
- filename: scriptgrain-com-discovery-api-openapi.yml
  format: yaml
  label: ScriptGrain Discovery API
  slug: scriptgrain-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-discovery-api-openapi.yml
- filename: scriptgrain-com-guest-sessions-api-openapi.yml
  format: yaml
  label: ScriptGrain Guest sessions API
  slug: scriptgrain-com-guest-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-guest-sessions-api-openapi.yml
- filename: scriptgrain-com-jobs-api-openapi.yml
  format: yaml
  label: ScriptGrain Jobs API
  slug: scriptgrain-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-jobs-api-openapi.yml
- filename: scriptgrain-com-page-rewrite-api-openapi.yml
  format: yaml
  label: ScriptGrain Page rewrite API
  slug: scriptgrain-com-page-rewrite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-page-rewrite-api-openapi.yml
- filename: scriptgrain-com-profiles-api-openapi.yml
  format: yaml
  label: ScriptGrain Profiles API
  slug: scriptgrain-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-profiles-api-openapi.yml
- filename: scriptgrain-com-scoring-api-openapi.yml
  format: yaml
  label: ScriptGrain Scoring API
  slug: scriptgrain-com-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-scoring-api-openapi.yml
- filename: scriptgrain-com-voice-brain-api-openapi.yml
  format: yaml
  label: ScriptGrain Voice Brain API
  slug: scriptgrain-com-voice-brain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-voice-brain-api-openapi.yml
- filename: scriptgrain-com-voice-monitor-api-openapi.yml
  format: yaml
  label: ScriptGrain Voice monitor API
  slug: scriptgrain-com-voice-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-voice-monitor-api-openapi.yml
- filename: scriptgrain-com-writing-api-openapi.yml
  format: yaml
  label: ScriptGrain Writing API
  slug: scriptgrain-com-writing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-writing-api-openapi.yml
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
  domain: scriptgrain.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 16:49:34 2027 GMT
  host: scriptgrain.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 07:33:39 2027 GMT
  host: auth.scriptgrain.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ScriptGrain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScriptGrain, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ScriptGrain
provider_slug: scriptgrain-com
slug: scriptgrain-com-domain-security
source_filename: scriptgrain-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scriptgrain.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 16:49:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: auth.scriptgrain.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 07:33:39 2027 GMT\n  hsts: null\ndomains:\n- domain: scriptgrain.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scriptgrain-com/security/scriptgrain-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Writing
- Voice
- Content Generation
- Software-as-a-Service
---
