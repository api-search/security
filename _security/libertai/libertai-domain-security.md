---
api_specs:
- filename: libertai-aleph-credits-api-openapi.yml
  format: yaml
  label: LibertAI Aleph Credits API
  slug: libertai-aleph-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/libertai/openapi/libertai-aleph-credits-api-openapi.yml
- filename: libertai-auth-api-openapi.yml
  format: yaml
  label: LibertAI Auth API
  slug: libertai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/libertai/openapi/libertai-auth-api-openapi.yml
- filename: libertai-health-api-openapi.yml
  format: yaml
  label: LibertAI Health API
  slug: libertai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/libertai/openapi/libertai-health-api-openapi.yml
- filename: libertai-models-api-openapi.yml
  format: yaml
  label: LibertAI Models API
  slug: libertai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/libertai/openapi/libertai-models-api-openapi.yml
- filename: libertai-proxy-api-openapi.yml
  format: yaml
  label: LibertAI Proxy API
  slug: libertai-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/libertai/openapi/libertai-proxy-api-openapi.yml
- filename: libertai-search-api-openapi.yml
  format: yaml
  label: LibertAI Search API
  slug: libertai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/libertai/openapi/libertai-search-api-openapi.yml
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
  domain: libertai.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 09:51:05 2027 GMT
  host: libertai.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 18:47:35 2027 GMT
  host: docs.libertai.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 07:06:44 2027 GMT
  host: api.libertai.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LibertAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LibertAI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LibertAI
provider_slug: libertai
slug: libertai-domain-security
source_filename: libertai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: libertai.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 09:51:05 2027 GMT\n  hsts: false\n- host: docs.libertai.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 18:47:35 2027 GMT\n  hsts: false\n- host: api.libertai.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 07:06:44 2027 GMT\n  hsts: null\ndomains:\n- domain: libertai.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/libertai/security/libertai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Inference
- Model Routing
- OpenAI-Compatible
- Decentralized
- Confidential Computing
- x402
---
