---
api_specs:
- filename: cognition-labs-attachments-api-openapi.yml
  format: yaml
  label: Cognition Labs Attachments API
  slug: cognition-labs-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-attachments-api-openapi.yml
- filename: cognition-labs-consumption-api-openapi.yml
  format: yaml
  label: Cognition Labs Consumption API
  slug: cognition-labs-consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-consumption-api-openapi.yml
- filename: cognition-labs-enterprise-v3-api-openapi.yml
  format: yaml
  label: Cognition Labs Enterprise (v3) API
  slug: cognition-labs-enterprise-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-enterprise-v3-api-openapi.yml
- filename: cognition-labs-knowledge-api-openapi.yml
  format: yaml
  label: Cognition Labs Knowledge API
  slug: cognition-labs-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-knowledge-api-openapi.yml
- filename: cognition-labs-messages-api-openapi.yml
  format: yaml
  label: Cognition Labs Messages API
  slug: cognition-labs-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-messages-api-openapi.yml
- filename: cognition-labs-organizations-v3-api-openapi.yml
  format: yaml
  label: Cognition Labs Organizations (v3) API
  slug: cognition-labs-organizations-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-organizations-v3-api-openapi.yml
- filename: cognition-labs-playbooks-api-openapi.yml
  format: yaml
  label: Cognition Labs Playbooks API
  slug: cognition-labs-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-playbooks-api-openapi.yml
- filename: cognition-labs-secrets-api-openapi.yml
  format: yaml
  label: Cognition Labs Secrets API
  slug: cognition-labs-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-secrets-api-openapi.yml
- filename: cognition-labs-sessions-api-openapi.yml
  format: yaml
  label: Cognition Labs Sessions API
  slug: cognition-labs-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-sessions-api-openapi.yml
- filename: cognition-labs-enterprise-api-openapi.yml
  format: yaml
  label: Cognition Labs Enterprise API
  slug: cognition-labs-enterprise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-enterprise-api-openapi.yml
- filename: cognition-labs-audit-logs-api-openapi.yml
  format: yaml
  label: Cognition Labs Audit Logs API
  slug: cognition-labs-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-audit-logs-api-openapi.yml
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
  domain: cognition.ai
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: devin.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 11:42:00 2027 GMT
  host: cognition.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 22:32:48 2027 GMT
  host: docs.devin.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  2 01:01:15 2027 GMT
  host: api.devin.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cognition Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cognition Labs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cognition Labs
provider_slug: cognition-labs
slug: cognition-labs-domain-security
source_filename: cognition-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cognition.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 11:42:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.devin.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 22:32:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.devin.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 01:01:15 2027 GMT\n  hsts: null\ndomains:\n- domain: cognition.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n  \
  \  checked: '2026-12-17'\n    published: false\n- domain: devin.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cognition-labs/security/cognition-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- AI Agents
- Autonomous Coding
- Software Engineering
- LLM
- Devin
---
