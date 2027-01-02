---
api_specs:
- filename: phoenix-annotation-configs-api-openapi.yml
  format: yaml
  label: Arize Phoenix Annotation Configs API
  slug: phoenix-annotation-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-annotation-configs-api-openapi.yml
- filename: phoenix-annotations-api-openapi.yml
  format: yaml
  label: Arize Phoenix Annotations API
  slug: phoenix-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-annotations-api-openapi.yml
- filename: phoenix-arize-phoenix-version-api-openapi.yml
  format: yaml
  label: Arize Phoenix Arize Phoenix Version API
  slug: phoenix-arize-phoenix-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-arize-phoenix-version-api-openapi.yml
- filename: phoenix-auth-api-openapi.yml
  format: yaml
  label: Arize Phoenix Auth API
  slug: phoenix-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-auth-api-openapi.yml
- filename: phoenix-chat-api-openapi.yml
  format: yaml
  label: Arize Phoenix Chat API
  slug: phoenix-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-chat-api-openapi.yml
- filename: phoenix-datasets-api-openapi.yml
  format: yaml
  label: Arize Phoenix Datasets API
  slug: phoenix-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-datasets-api-openapi.yml
- filename: phoenix-experiments-api-openapi.yml
  format: yaml
  label: Arize Phoenix Experiments API
  slug: phoenix-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-experiments-api-openapi.yml
- filename: phoenix-healthz-api-openapi.yml
  format: yaml
  label: Arize Phoenix Healthz API
  slug: phoenix-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-healthz-api-openapi.yml
- filename: phoenix-projects-api-openapi.yml
  format: yaml
  label: Arize Phoenix Projects API
  slug: phoenix-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-projects-api-openapi.yml
- filename: phoenix-prompts-api-openapi.yml
  format: yaml
  label: Arize Phoenix Prompts API
  slug: phoenix-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-prompts-api-openapi.yml
- filename: phoenix-readyz-api-openapi.yml
  format: yaml
  label: Arize Phoenix Readyz API
  slug: phoenix-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-readyz-api-openapi.yml
- filename: phoenix-secrets-api-openapi.yml
  format: yaml
  label: Arize Phoenix Secrets API
  slug: phoenix-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-secrets-api-openapi.yml
- filename: phoenix-sessions-api-openapi.yml
  format: yaml
  label: Arize Phoenix Sessions API
  slug: phoenix-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-sessions-api-openapi.yml
- filename: phoenix-spans-api-openapi.yml
  format: yaml
  label: Arize Phoenix Spans API
  slug: phoenix-spans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-spans-api-openapi.yml
- filename: phoenix-traces-api-openapi.yml
  format: yaml
  label: Arize Phoenix Traces API
  slug: phoenix-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-traces-api-openapi.yml
- filename: phoenix-users-api-openapi.yml
  format: yaml
  label: Arize Phoenix Users API
  slug: phoenix-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-users-api-openapi.yml
- filename: phoenix-oauth2-api-openapi.yml
  format: yaml
  label: Arize Phoenix Oauth2 API
  slug: phoenix-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenix/openapi/phoenix-oauth2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: arize.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
  - stripe
hosts:
- cert_expires: Feb  8 10:16:28 2027 GMT
  host: arize.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 00:17:11 2027 GMT
  host: app.phoenix.arize.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Arize Phoenix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arize Phoenix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Arize Phoenix
provider_slug: phoenix
slug: phoenix-domain-security
source_filename: phoenix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arize.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:16:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.phoenix.arize.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 00:17:11 2027 GMT\n  hsts: false\ndomains:\n- domain: arize.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phoenix/security/phoenix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- LLM Observability
- AI Evaluation
- OpenTelemetry
- Tracing
- LLMOps
- AI Monitoring
- Open Source
- Prompt Engineering
- Datasets
- Experiments
---
