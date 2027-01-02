---
api_specs:
- filename: abmeter-ai-agent-feedback-api-openapi.yml
  format: yaml
  label: ABMeter Agent Feedback API
  slug: abmeter-ai-agent-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-agent-feedback-api-openapi.yml
- filename: abmeter-ai-assignment-config-api-openapi.yml
  format: yaml
  label: ABMeter Assignment Config API
  slug: abmeter-ai-assignment-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-assignment-config-api-openapi.yml
- filename: abmeter-ai-audiences-api-openapi.yml
  format: yaml
  label: ABMeter Audiences API
  slug: abmeter-ai-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-audiences-api-openapi.yml
- filename: abmeter-ai-event-types-api-openapi.yml
  format: yaml
  label: ABMeter Event Types API
  slug: abmeter-ai-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-event-types-api-openapi.yml
- filename: abmeter-ai-events-api-openapi.yml
  format: yaml
  label: ABMeter Events API
  slug: abmeter-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-events-api-openapi.yml
- filename: abmeter-ai-experiments-api-openapi.yml
  format: yaml
  label: ABMeter Experiments API
  slug: abmeter-ai-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-experiments-api-openapi.yml
- filename: abmeter-ai-exposures-api-openapi.yml
  format: yaml
  label: ABMeter Exposures API
  slug: abmeter-ai-exposures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-exposures-api-openapi.yml
- filename: abmeter-ai-feature-flags-api-openapi.yml
  format: yaml
  label: ABMeter Feature Flags API
  slug: abmeter-ai-feature-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-feature-flags-api-openapi.yml
- filename: abmeter-ai-metrics-api-openapi.yml
  format: yaml
  label: ABMeter Metrics API
  slug: abmeter-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-metrics-api-openapi.yml
- filename: abmeter-ai-parameters-api-openapi.yml
  format: yaml
  label: ABMeter Parameters API
  slug: abmeter-ai-parameters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-parameters-api-openapi.yml
- filename: abmeter-ai-spaces-api-openapi.yml
  format: yaml
  label: ABMeter Spaces API
  slug: abmeter-ai-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-spaces-api-openapi.yml
- filename: abmeter-ai-up-api-openapi.yml
  format: yaml
  label: ABMeter Up API
  slug: abmeter-ai-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-up-api-openapi.yml
- filename: abmeter-ai-user-assignments-api-openapi.yml
  format: yaml
  label: ABMeter User Assignments API
  slug: abmeter-ai-user-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-user-assignments-api-openapi.yml
- filename: abmeter-ai-variants-api-openapi.yml
  format: yaml
  label: ABMeter Variants API
  slug: abmeter-ai-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abmeter-ai/openapi/abmeter-ai-variants-api-openapi.yml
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
  domain: abmeter.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 20 13:58:26 2027 GMT
  host: abmeter.ai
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
name: ABMeter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ABMeter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ABMeter
provider_slug: abmeter-ai
slug: abmeter-ai-domain-security
source_filename: abmeter-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abmeter.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 13:58:26 2027 GMT\n  hsts: false\ndomains:\n- domain: abmeter.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abmeter-ai/security/abmeter-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- A/B Testing
- Analytics
- Experimentation
- Software-as-a-Service
- Developer Tools
---
