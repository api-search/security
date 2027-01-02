---
api_specs:
- filename: centml-clusters-api-openapi.yml
  format: yaml
  label: CentML Clusters API
  slug: centml-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centml/openapi/centml-clusters-api-openapi.yml
- filename: centml-completions-api-openapi.yml
  format: yaml
  label: CentML Completions API
  slug: centml-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centml/openapi/centml-completions-api-openapi.yml
- filename: centml-deployments-api-openapi.yml
  format: yaml
  label: CentML Deployments API
  slug: centml-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centml/openapi/centml-deployments-api-openapi.yml
- filename: centml-models-api-openapi.yml
  format: yaml
  label: CentML Models API
  slug: centml-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centml/openapi/centml-models-api-openapi.yml
- filename: centml-chat-completions-api-openapi.yml
  format: yaml
  label: CentML Chat Completions API
  slug: centml-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centml/openapi/centml-chat-completions-api-openapi.yml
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
  domain: centml.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - notion
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: centml.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: centml.ai
  https: false
  https_record:
    present: false
- host: docs.centml.ai
  https: false
  https_record:
    present: false
- cert_expires: Feb 16 22:00:46 2027 GMT
  host: api.centml.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CentML Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CentML, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CentML
provider_slug: centml
slug: centml-domain-security
source_filename: centml-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: centml.ai\n  https_record:\n    present: false\n  https: false\n- host: docs.centml.ai\n  https_record:\n    present: false\n  https: false\n- host: api.centml.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 22:00:46 2027 GMT\n  hsts: null\ndomains:\n- domain: centml.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - notion\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: centml.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/centml/security/centml-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- LLM
- Inference
- Serverless
- GPU
- Real-Time
---
