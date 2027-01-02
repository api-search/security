---
api_specs:
- filename: ai-visionary-xyz-entity-api-openapi.yml
  format: yaml
  label: AI Visionary Entity API
  slug: ai-visionary-xyz-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-visionary-xyz/openapi/ai-visionary-xyz-entity-api-openapi.yml
- filename: ai-visionary-xyz-live-api-openapi.yml
  format: yaml
  label: AI Visionary Live API
  slug: ai-visionary-xyz-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-visionary-xyz/openapi/ai-visionary-xyz-live-api-openapi.yml
- filename: ai-visionary-xyz-llm-api-openapi.yml
  format: yaml
  label: AI Visionary Llm API
  slug: ai-visionary-xyz-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-visionary-xyz/openapi/ai-visionary-xyz-llm-api-openapi.yml
- filename: ai-visionary-xyz-search-api-openapi.yml
  format: yaml
  label: AI Visionary Search API
  slug: ai-visionary-xyz-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-visionary-xyz/openapi/ai-visionary-xyz-search-api-openapi.yml
- filename: ai-visionary-xyz-stats-api-openapi.yml
  format: yaml
  label: AI Visionary Stats API
  slug: ai-visionary-xyz-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-visionary-xyz/openapi/ai-visionary-xyz-stats-api-openapi.yml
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
  domain: ai-visionary.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 21:19:31 2027 GMT
  host: ai-visionary.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AI Visionary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Visionary, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: AI Visionary
provider_slug: ai-visionary-xyz
slug: ai-visionary-xyz-domain-security
source_filename: ai-visionary-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ai-visionary.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 21:19:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ai-visionary.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ai-visionary-xyz/security/ai-visionary-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Data-Structuring
- AI Readiness
- Knowledge-Representation
- Services
---
