---
api_specs:
- filename: leadspace-authorization-api-openapi.yml
  format: yaml
  label: Leadspace Authorization API
  slug: leadspace-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadspace/openapi/leadspace-authorization-api-openapi.yml
- filename: leadspace-discovery-api-openapi.yml
  format: yaml
  label: Leadspace Discovery API
  slug: leadspace-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadspace/openapi/leadspace-discovery-api-openapi.yml
- filename: leadspace-enrichment-api-openapi.yml
  format: yaml
  label: Leadspace Enrichment API
  slug: leadspace-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadspace/openapi/leadspace-enrichment-api-openapi.yml
- filename: leadspace-intent-api-openapi.yml
  format: yaml
  label: Leadspace Intent API
  slug: leadspace-intent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadspace/openapi/leadspace-intent-api-openapi.yml
- filename: leadspace-results-api-openapi.yml
  format: yaml
  label: Leadspace Results API
  slug: leadspace-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadspace/openapi/leadspace-results-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: leadspace.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 15:02:38 2027 GMT
  host: www.leadspace.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 23:39:40 2027 GMT
  host: support.leadspace.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 08:28:55 2027 GMT
  host: apigw.leadspace.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Leadspace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Leadspace, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Leadspace
provider_slug: leadspace
slug: leadspace-domain-security
source_filename: leadspace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.leadspace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:02:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.leadspace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:39:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apigw.leadspace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 08:28:55 2027 GMT\n  hsts: null\ndomains:\n- domain: leadspace.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n  \
  \  published: false\n"
source_yaml_url: https://artifacts.apis.io/leadspace/security/leadspace-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- MCP
- AI Agents
- B2B Data
- Customer Data Platform
- Data Enrichment
- Intent Data
- Sales Intelligence
- Account Based Marketing
- Identity Resolution
- Firmographics
- Lead Scoring
- Company
---
