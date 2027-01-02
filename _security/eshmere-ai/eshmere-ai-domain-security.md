---
api_specs:
- filename: eshmere-ai-drafting-api-openapi.yml
  format: yaml
  label: Eshmere Ltd Drafting API
  slug: eshmere-ai-drafting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eshmere-ai/openapi/eshmere-ai-drafting-api-openapi.yml
- filename: eshmere-ai-pipeline-api-openapi.yml
  format: yaml
  label: Eshmere Ltd Pipeline API
  slug: eshmere-ai-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eshmere-ai/openapi/eshmere-ai-pipeline-api-openapi.yml
- filename: eshmere-ai-read-api-openapi.yml
  format: yaml
  label: Eshmere Ltd Read API
  slug: eshmere-ai-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eshmere-ai/openapi/eshmere-ai-read-api-openapi.yml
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
  domain: eshmere.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 22:59:45 2027 GMT
  host: www.eshmere.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 06:28:29 2027 GMT
  host: mcp.tenda.eshmere.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Eshmere Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eshmere Ltd, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Eshmere Ltd
provider_slug: eshmere-ai
slug: eshmere-ai-domain-security
source_filename: eshmere-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eshmere.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 22:59:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.tenda.eshmere.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 06:28:29 2027 GMT\n  hsts: null\ndomains:\n- domain: eshmere.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eshmere-ai/security/eshmere-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Public Procurement
- Real Estate
- Automation
- Software-as-a-Service
---
