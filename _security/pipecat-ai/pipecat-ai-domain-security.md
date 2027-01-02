---
api_specs:
- filename: pipecat-ai-agents-api-openapi.yml
  format: yaml
  label: Pipecat Agents API
  slug: pipecat-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecat-ai/openapi/pipecat-ai-agents-api-openapi.yml
- filename: pipecat-ai-builds-api-openapi.yml
  format: yaml
  label: Pipecat Builds API
  slug: pipecat-ai-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecat-ai/openapi/pipecat-ai-builds-api-openapi.yml
- filename: pipecat-ai-organization-api-openapi.yml
  format: yaml
  label: Pipecat Organization API
  slug: pipecat-ai-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecat-ai/openapi/pipecat-ai-organization-api-openapi.yml
- filename: pipecat-ai-secrets-api-openapi.yml
  format: yaml
  label: Pipecat Secrets API
  slug: pipecat-ai-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecat-ai/openapi/pipecat-ai-secrets-api-openapi.yml
- filename: pipecat-ai-sessions-api-openapi.yml
  format: yaml
  label: Pipecat Sessions API
  slug: pipecat-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecat-ai/openapi/pipecat-ai-sessions-api-openapi.yml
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
  domain: pipecat.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:help@daily.co"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: daily.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 11:48:41 2027 GMT
  host: www.pipecat.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 13:05:07 2027 GMT
  host: docs.pipecat.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 01:53:05 2027 GMT
  host: api.pipecat.daily.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pipecat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pipecat, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Pipecat
provider_slug: pipecat-ai
slug: pipecat-ai-domain-security
source_filename: pipecat-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pipecat.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:48:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.pipecat.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 13:05:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.pipecat.daily.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 01:53:05 2027 GMT\n  hsts: null\ndomains:\n- domain: pipecat.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: daily.co\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:help@daily.co\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pipecat-ai/security/pipecat-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Voice
- Multi-Modal
- Agents
- Real-Time
- Framework
---
