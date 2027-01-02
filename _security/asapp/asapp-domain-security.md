---
api_specs:
- filename: asapp-autocompose-api-openapi.yml
  format: yaml
  label: ASAPP AutoCompose API
  slug: asapp-autocompose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-autocompose-api-openapi.yml
- filename: asapp-autosummary-api-openapi.yml
  format: yaml
  label: ASAPP AutoSummary API
  slug: asapp-autosummary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-autosummary-api-openapi.yml
- filename: asapp-autotranscribe-api-openapi.yml
  format: yaml
  label: ASAPP AutoTranscribe API
  slug: asapp-autotranscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-autotranscribe-api-openapi.yml
- filename: asapp-autotranscribe-media-gateway-api-openapi.yml
  format: yaml
  label: ASAPP AutoTranscribe Media Gateway API
  slug: asapp-autotranscribe-media-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-autotranscribe-media-gateway-api-openapi.yml
- filename: asapp-configuration-api-openapi.yml
  format: yaml
  label: ASAPP Configuration API
  slug: asapp-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-configuration-api-openapi.yml
- filename: asapp-conversations-api-openapi.yml
  format: yaml
  label: ASAPP Conversations API
  slug: asapp-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-conversations-api-openapi.yml
- filename: asapp-disengage-api-openapi.yml
  format: yaml
  label: ASAPP Disengage API
  slug: asapp-disengage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-disengage-api-openapi.yml
- filename: asapp-engage-api-openapi.yml
  format: yaml
  label: ASAPP Engage API
  slug: asapp-engage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-engage-api-openapi.yml
- filename: asapp-file-exporter-api-openapi.yml
  format: yaml
  label: ASAPP File Exporter API
  slug: asapp-file-exporter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-file-exporter-api-openapi.yml
- filename: asapp-generativeagent-api-openapi.yml
  format: yaml
  label: ASAPP GenerativeAgent API
  slug: asapp-generativeagent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-generativeagent-api-openapi.yml
- filename: asapp-health-check-api-openapi.yml
  format: yaml
  label: ASAPP Health Check API
  slug: asapp-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-health-check-api-openapi.yml
- filename: asapp-knowledge-base-api-openapi.yml
  format: yaml
  label: ASAPP Knowledge Base API
  slug: asapp-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-knowledge-base-api-openapi.yml
- filename: asapp-metadata-api-openapi.yml
  format: yaml
  label: ASAPP Metadata API
  slug: asapp-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-metadata-api-openapi.yml
- filename: asapp-twilio-media-stream-api-openapi.yml
  format: yaml
  label: ASAPP Twilio Media Stream API
  slug: asapp-twilio-media-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp/openapi/asapp-twilio-media-stream-api-openapi.yml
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
  domain: asapp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Feb 13 18:23:40 2027 GMT
  host: www.asapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 05:14:50 2027 GMT
  host: docs.asapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 13:24:01 2027 GMT
  host: api.asapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ASAPP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ASAPP, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ASAPP
provider_slug: asapp
slug: asapp-domain-security
source_filename: asapp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.asapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:23:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.asapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 05:14:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.asapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 13:24:01 2027 GMT\n  hsts: null\ndomains:\n- domain: asapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/asapp/security/asapp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Conversational AI
- Contact Center
- Customer Experience
- Customer Service
- Generative AI
- Agent Assist
- Speech Recognition
- Knowledge Base
---
