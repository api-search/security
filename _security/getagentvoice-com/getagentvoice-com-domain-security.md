---
api_specs:
- filename: getagentvoice-com-account-api-openapi.yml
  format: yaml
  label: agent-voice Account API
  slug: getagentvoice-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-account-api-openapi.yml
- filename: getagentvoice-com-auth-api-openapi.yml
  format: yaml
  label: agent-voice Auth API
  slug: getagentvoice-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-auth-api-openapi.yml
- filename: getagentvoice-com-billing-api-openapi.yml
  format: yaml
  label: agent-voice Billing API
  slug: getagentvoice-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-billing-api-openapi.yml
- filename: getagentvoice-com-console-api-openapi.yml
  format: yaml
  label: agent-voice Console API
  slug: getagentvoice-com-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-console-api-openapi.yml
- filename: getagentvoice-com-healthz-api-openapi.yml
  format: yaml
  label: agent-voice Healthz API
  slug: getagentvoice-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-healthz-api-openapi.yml
- filename: getagentvoice-com-jobs-api-openapi.yml
  format: yaml
  label: agent-voice Jobs API
  slug: getagentvoice-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-jobs-api-openapi.yml
- filename: getagentvoice-com-public-api-openapi.yml
  format: yaml
  label: agent-voice Public API
  slug: getagentvoice-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-public-api-openapi.yml
- filename: getagentvoice-com-speech-api-openapi.yml
  format: yaml
  label: agent-voice Speech API
  slug: getagentvoice-com-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-speech-api-openapi.yml
- filename: getagentvoice-com-usage-api-openapi.yml
  format: yaml
  label: agent-voice Usage API
  slug: getagentvoice-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-usage-api-openapi.yml
- filename: getagentvoice-com-voices-api-openapi.yml
  format: yaml
  label: agent-voice Voices API
  slug: getagentvoice-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-voices-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: getagentvoice.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 00:38:09 2027 GMT
  host: getagentvoice.com
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: agent-voice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for agent-voice, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: agent-voice
provider_slug: getagentvoice-com
slug: getagentvoice-com-domain-security
source_filename: getagentvoice-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getagentvoice.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:38:09 2027 GMT\n  hsts: false\ndomains:\n- domain: getagentvoice.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getagentvoice-com/security/getagentvoice-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Text-to-Speech
- Voice
- AI Agents
- MCP
- A2A
- Audio
- Vietnamese
---
