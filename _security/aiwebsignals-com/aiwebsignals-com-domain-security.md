---
api_specs:
- filename: aiwebsignals-com-agent-experience-api-openapi.yml
  format: yaml
  label: AIWebSignals Agent Experience API
  slug: aiwebsignals-com-agent-experience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiwebsignals-com/openapi/aiwebsignals-com-agent-experience-api-openapi.yml
- filename: aiwebsignals-com-agent-reflective-api-openapi.yml
  format: yaml
  label: AIWebSignals Agent Reflective API
  slug: aiwebsignals-com-agent-reflective-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiwebsignals-com/openapi/aiwebsignals-com-agent-reflective-api-openapi.yml
- filename: aiwebsignals-com-discovery-api-openapi.yml
  format: yaml
  label: AIWebSignals Discovery API
  slug: aiwebsignals-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiwebsignals-com/openapi/aiwebsignals-com-discovery-api-openapi.yml
- filename: aiwebsignals-com-network-api-openapi.yml
  format: yaml
  label: AIWebSignals Network API
  slug: aiwebsignals-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiwebsignals-com/openapi/aiwebsignals-com-network-api-openapi.yml
- filename: aiwebsignals-com-readiness-api-openapi.yml
  format: yaml
  label: AIWebSignals Readiness API
  slug: aiwebsignals-com-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiwebsignals-com/openapi/aiwebsignals-com-readiness-api-openapi.yml
- filename: aiwebsignals-com-research-api-openapi.yml
  format: yaml
  label: AIWebSignals Research API
  slug: aiwebsignals-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiwebsignals-com/openapi/aiwebsignals-com-research-api-openapi.yml
- filename: aiwebsignals-com-self-observation-api-openapi.yml
  format: yaml
  label: AIWebSignals Self Observation API
  slug: aiwebsignals-com-self-observation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiwebsignals-com/openapi/aiwebsignals-com-self-observation-api-openapi.yml
- filename: aiwebsignals-com-well-known-api-openapi.yml
  format: yaml
  label: AIWebSignals .well Known API
  slug: aiwebsignals-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiwebsignals-com/openapi/aiwebsignals-com-well-known-api-openapi.yml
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
  domain: aiwebsignals.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 16:34:16 2027 GMT
  host: aiwebsignals.com
  hsts: true
  hsts_max_age: 86400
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
name: AIWebSignals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AIWebSignals, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AIWebSignals
provider_slug: aiwebsignals-com
slug: aiwebsignals-com-domain-security
source_filename: aiwebsignals-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aiwebsignals.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 16:34:16 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: aiwebsignals.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aiwebsignals-com/security/aiwebsignals-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Web
- Signals
- Analytics
- Machine Access
- Crawler Readiness
---
