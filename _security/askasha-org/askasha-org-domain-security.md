---
api_specs:
- filename: askasha-org-a2a-api-openapi.yml
  format: yaml
  label: Asha A2A API
  slug: askasha-org-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-a2a-api-openapi.yml
- filename: askasha-org-agent-knowledge-api-openapi.yml
  format: yaml
  label: Asha Agent knowledge API
  slug: askasha-org-agent-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-agent-knowledge-api-openapi.yml
- filename: askasha-org-anthropic-compatible-api-openapi.yml
  format: yaml
  label: Asha Anthropic Compatible API
  slug: askasha-org-anthropic-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-anthropic-compatible-api-openapi.yml
- filename: askasha-org-audit-api-openapi.yml
  format: yaml
  label: Asha Audit API
  slug: askasha-org-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-audit-api-openapi.yml
- filename: askasha-org-baa-api-openapi.yml
  format: yaml
  label: Asha BAA API
  slug: askasha-org-baa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-baa-api-openapi.yml
- filename: askasha-org-benchmarks-api-openapi.yml
  format: yaml
  label: Asha Benchmarks API
  slug: askasha-org-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-benchmarks-api-openapi.yml
- filename: askasha-org-clinical-tools-api-openapi.yml
  format: yaml
  label: Asha Clinical tools API
  slug: askasha-org-clinical-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-clinical-tools-api-openapi.yml
- filename: askasha-org-discovery-api-openapi.yml
  format: yaml
  label: Asha Discovery API
  slug: askasha-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-discovery-api-openapi.yml
- filename: askasha-org-falsification-api-openapi.yml
  format: yaml
  label: Asha Falsification API
  slug: askasha-org-falsification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-falsification-api-openapi.yml
- filename: askasha-org-keys-and-billing-api-openapi.yml
  format: yaml
  label: Asha Keys and billing API
  slug: askasha-org-keys-and-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-keys-and-billing-api-openapi.yml
- filename: askasha-org-migration-api-openapi.yml
  format: yaml
  label: Asha Migration API
  slug: askasha-org-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-migration-api-openapi.yml
- filename: askasha-org-openai-compatible-api-openapi.yml
  format: yaml
  label: Asha Open AI Compatible API
  slug: askasha-org-openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askasha-org/openapi/askasha-org-openai-compatible-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: askasha.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 02:09:13 2027 GMT
  host: askasha.org
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Asha Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Asha, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Asha
provider_slug: askasha-org
slug: askasha-org-domain-security
source_filename: askasha-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: askasha.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 02:09:13 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: askasha.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/askasha-org/security/askasha-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI health
- Consumer Health
- Medical AI
- Health chatbot
- Clinical Support
- A2A
- OpenAI-Compatible
- Clinical Decision Support
---
