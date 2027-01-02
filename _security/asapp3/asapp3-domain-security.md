---
api_specs:
- filename: asapp3-autocompose-api-openapi.yml
  format: yaml
  label: Asapp3 Auto Compose API
  slug: asapp3-autocompose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp3/openapi/asapp3-autocompose-api-openapi.yml
- filename: asapp3-autosummary-api-openapi.yml
  format: yaml
  label: Asapp3 Auto Summary API
  slug: asapp3-autosummary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp3/openapi/asapp3-autosummary-api-openapi.yml
- filename: asapp3-autotranscribe-api-openapi.yml
  format: yaml
  label: Asapp3 Auto Transcribe API
  slug: asapp3-autotranscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp3/openapi/asapp3-autotranscribe-api-openapi.yml
- filename: asapp3-autotranscribe-media-gateway-api-openapi.yml
  format: yaml
  label: Asapp3 AutoTranscribe Media Gateway API
  slug: asapp3-autotranscribe-media-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp3/openapi/asapp3-autotranscribe-media-gateway-api-openapi.yml
- filename: asapp3-conversations-api-openapi.yml
  format: yaml
  label: Asapp3 Conversations API
  slug: asapp3-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp3/openapi/asapp3-conversations-api-openapi.yml
- filename: asapp3-file-exporter-api-openapi.yml
  format: yaml
  label: Asapp3 File Exporter API
  slug: asapp3-file-exporter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp3/openapi/asapp3-file-exporter-api-openapi.yml
- filename: asapp3-generativeagent-api-openapi.yml
  format: yaml
  label: Asapp3 Generative Agent API
  slug: asapp3-generativeagent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp3/openapi/asapp3-generativeagent-api-openapi.yml
- filename: asapp3-health-check-api-openapi.yml
  format: yaml
  label: Asapp3 Health Check API
  slug: asapp3-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp3/openapi/asapp3-health-check-api-openapi.yml
- filename: asapp3-knowledge-base-api-openapi.yml
  format: yaml
  label: Asapp3 Knowledge Base API
  slug: asapp3-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp3/openapi/asapp3-knowledge-base-api-openapi.yml
- filename: asapp3-metadata-api-openapi.yml
  format: yaml
  label: Asapp3 Metadata API
  slug: asapp3-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asapp3/openapi/asapp3-metadata-api-openapi.yml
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
- cert_expires: Jan 19 13:22:16 2027 GMT
  host: api.sandbox.asapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Asapp3 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Asapp3, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Asapp3
provider_slug: asapp3
slug: asapp3-domain-security
source_filename: asapp3-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.asapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:23:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.asapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 05:14:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sandbox.asapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 13:22:16 2027 GMT\n  hsts: null\ndomains:\n- domain: asapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/asapp3/security/asapp3-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Customer Experience
- Enterprise
- Contact Center
- Platform
- Company
---
