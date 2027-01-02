---
api_specs:
- filename: ai-portal-ai-ai-portal-public-api-api-openapi.yml
  format: yaml
  label: AI-Portal AI Portal Public API
  slug: ai-portal-ai-ai-portal-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-portal-ai/openapi/ai-portal-ai-ai-portal-public-api-api-openapi.yml
- filename: ai-portal-ai-glossary-api-openapi.yml
  format: yaml
  label: AI-Portal Glossary API
  slug: ai-portal-ai-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-portal-ai/openapi/ai-portal-ai-glossary-api-openapi.yml
- filename: ai-portal-ai-news-api-openapi.yml
  format: yaml
  label: AI-Portal News API
  slug: ai-portal-ai-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-portal-ai/openapi/ai-portal-ai-news-api-openapi.yml
- filename: ai-portal-ai-regulations-api-openapi.yml
  format: yaml
  label: AI-Portal Regulations API
  slug: ai-portal-ai-regulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-portal-ai/openapi/ai-portal-ai-regulations-api-openapi.yml
- filename: ai-portal-ai-releases-api-openapi.yml
  format: yaml
  label: AI-Portal Releases API
  slug: ai-portal-ai-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-portal-ai/openapi/ai-portal-ai-releases-api-openapi.yml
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
  domain: ai-portal.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 05:07:27 2027 GMT
  host: www.ai-portal.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AI-Portal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI-Portal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AI-Portal
provider_slug: ai-portal-ai
slug: ai-portal-ai-domain-security
source_filename: ai-portal-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ai-portal.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 05:07:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ai-portal.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ai-portal-ai/security/ai-portal-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- News
- Tools
- Courses
- Compliance
- Company
---
