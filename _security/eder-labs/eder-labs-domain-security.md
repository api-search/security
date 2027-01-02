---
api_specs:
- filename: eder-labs-ingestion-api-openapi.yml
  format: yaml
  label: Eder Labs Ingestion API
  slug: eder-labs-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eder-labs/openapi/eder-labs-ingestion-api-openapi.yml
- filename: eder-labs-meta-api-openapi.yml
  format: yaml
  label: Eder Labs Meta API
  slug: eder-labs-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eder-labs/openapi/eder-labs-meta-api-openapi.yml
- filename: eder-labs-query-api-openapi.yml
  format: yaml
  label: Eder Labs Query API
  slug: eder-labs-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eder-labs/openapi/eder-labs-query-api-openapi.yml
- filename: eder-labs-users-api-openapi.yml
  format: yaml
  label: Eder Labs Users API
  slug: eder-labs-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eder-labs/openapi/eder-labs-users-api-openapi.yml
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
  domain: eder.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: buildpersona.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 16 02:44:31 2027 GMT
  host: www.eder.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 07:36:44 2027 GMT
  host: docs.buildpersona.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Eder Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eder Labs, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Eder Labs
provider_slug: eder-labs
slug: eder-labs-domain-security
source_filename: eder-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eder.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 02:44:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.buildpersona.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 07:36:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: eder.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: buildpersona.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eder-labs/security/eder-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Cloud Saas
- AI Agents
- Memory
- Knowledge Graph
- Personalization
- Privacy
- Open Source
- Developer Tools
- RAG
---
