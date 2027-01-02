---
api_specs:
- filename: overfit-de-agent-interaction-api-openapi.yml
  format: yaml
  label: Overfit Agent Interaction API
  slug: overfit-de-agent-interaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-agent-interaction-api-openapi.yml
- filename: overfit-de-agents-api-openapi.yml
  format: yaml
  label: Overfit Agents API
  slug: overfit-de-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-agents-api-openapi.yml
- filename: overfit-de-aithra-api-openapi.yml
  format: yaml
  label: Overfit Aithra API
  slug: overfit-de-aithra-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-aithra-api-openapi.yml
- filename: overfit-de-conversations-api-openapi.yml
  format: yaml
  label: Overfit Conversations API
  slug: overfit-de-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-conversations-api-openapi.yml
- filename: overfit-de-feedback-api-openapi.yml
  format: yaml
  label: Overfit Feedback API
  slug: overfit-de-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-feedback-api-openapi.yml
- filename: overfit-de-graph-configs-api-openapi.yml
  format: yaml
  label: Overfit Graph Configs API
  slug: overfit-de-graph-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-graph-configs-api-openapi.yml
- filename: overfit-de-graphs-api-openapi.yml
  format: yaml
  label: Overfit Graphs API
  slug: overfit-de-graphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-graphs-api-openapi.yml
- filename: overfit-de-insights-api-openapi.yml
  format: yaml
  label: Overfit Insights API
  slug: overfit-de-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-insights-api-openapi.yml
- filename: overfit-de-letter-v2-api-openapi.yml
  format: yaml
  label: Overfit Letter V2 API
  slug: overfit-de-letter-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-letter-v2-api-openapi.yml
- filename: overfit-de-models-api-openapi.yml
  format: yaml
  label: Overfit Models API
  slug: overfit-de-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-models-api-openapi.yml
- filename: overfit-de-questions-api-openapi.yml
  format: yaml
  label: Overfit Questions API
  slug: overfit-de-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-questions-api-openapi.yml
- filename: overfit-de-sources-api-openapi.yml
  format: yaml
  label: Overfit Sources API
  slug: overfit-de-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-sources-api-openapi.yml
- filename: overfit-de-system-api-openapi.yml
  format: yaml
  label: Overfit System API
  slug: overfit-de-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-system-api-openapi.yml
- filename: overfit-de-tools-api-openapi.yml
  format: yaml
  label: Overfit Tools API
  slug: overfit-de-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overfit-de/openapi/overfit-de-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: overfit.de
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  7 12:29:00 2027 GMT
  host: overfit.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 12:29:00 2027 GMT
  host: www.overfit.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 12:29:00 2027 GMT
  host: api.overfit.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Overfit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Overfit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Overfit
provider_slug: overfit-de
slug: overfit-de-domain-security
source_filename: overfit-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: overfit.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:29:00 2027 GMT\n  hsts: false\n- host: www.overfit.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:29:00 2027 GMT\n  hsts: false\n- host: api.overfit.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 12:29:00 2027 GMT\n  hsts: null\ndomains:\n- domain: overfit.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/overfit-de/security/overfit-de-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Edge Computing
- Industrial Automation
- Data Sovereignty
- German
---
