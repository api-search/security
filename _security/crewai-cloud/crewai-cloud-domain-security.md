---
api_specs:
- filename: crewai-amp-webhooks-asyncapi.yml
  format: yaml
  label: CrewAI AMP Webhook Streaming
  slug: crewai-amp-webhook-streaming
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/crewai-cloud/asyncapi/crewai-amp-webhooks-asyncapi.yml
- filename: crewai-cloud-blog-posts-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Blog Posts API
  slug: crewai-cloud-blog-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-blog-posts-api-openapi.yml
- filename: crewai-cloud-case-studies-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Case Studies API
  slug: crewai-cloud-case-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-case-studies-api-openapi.yml
- filename: crewai-cloud-events-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Events API
  slug: crewai-cloud-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-events-api-openapi.yml
- filename: crewai-cloud-health-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Health API
  slug: crewai-cloud-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-health-api-openapi.yml
- filename: crewai-cloud-webinars-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Webinars API
  slug: crewai-cloud-webinars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-webinars-api-openapi.yml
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
  domain: crewai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 27 10:17:28 2027 GMT
  host: www.crewai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 07:51:36 2027 GMT
  host: docs.crewai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 17:39:46 2027 GMT
  host: crewai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CrewAI Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CrewAI Cloud, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CrewAI Cloud
provider_slug: crewai-cloud
slug: crewai-cloud-domain-security
source_filename: crewai-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.crewai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 10:17:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.crewai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:51:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: crewai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 17:39:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: crewai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crewai-cloud/security/crewai-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- AI Agent Platform
- Agent Orchestration
- Multi-Agent Systems
- Agent Management Platform
- Managed Agents
- Automation
- Observability
- Human-in-the-loop
- A2A
---
