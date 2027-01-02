---
api_specs:
- filename: inflection-chat-api-openapi.yml
  format: yaml
  label: Inflection AI Chat API
  slug: inflection-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflection/openapi/inflection-chat-api-openapi.yml
- filename: inflection-discovery-api-openapi.yml
  format: yaml
  label: Inflection AI Discovery API
  slug: inflection-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflection/openapi/inflection-discovery-api-openapi.yml
- filename: inflection-embeddings-api-openapi.yml
  format: yaml
  label: Inflection AI Embeddings API
  slug: inflection-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflection/openapi/inflection-embeddings-api-openapi.yml
- filename: inflection-external-api-openapi.yml
  format: yaml
  label: Inflection AI External API
  slug: inflection-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflection/openapi/inflection-external-api-openapi.yml
- filename: inflection-status-api-openapi.yml
  format: yaml
  label: Inflection AI Status API
  slug: inflection-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflection/openapi/inflection-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: inflection.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: inf7ks8.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 20:32:07 2027 GMT
  host: inflection.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developers.inflection.ai
  https: false
  https_record:
    present: false
- host: layercake.pubwestus3.inf7ks8.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Inflection AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inflection AI, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Inflection AI
provider_slug: inflection
slug: inflection-domain-security
source_filename: inflection-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inflection.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 20:32:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.inflection.ai\n  https_record:\n    present: false\n  https: false\n- host: layercake.pubwestus3.inf7ks8.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: inflection.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: inf7ks8.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inflection/security/inflection-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Personal AI
- PI
- Foundation Models
- Empathetic AI
---
