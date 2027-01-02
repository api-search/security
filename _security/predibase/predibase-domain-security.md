---
api_specs:
- filename: predibase-adapters-api-openapi.yml
  format: yaml
  label: Predibase Adapters API
  slug: predibase-adapters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predibase/openapi/predibase-adapters-api-openapi.yml
- filename: predibase-batch-inference-api-openapi.yml
  format: yaml
  label: Predibase Batch Inference API
  slug: predibase-batch-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predibase/openapi/predibase-batch-inference-api-openapi.yml
- filename: predibase-datasets-api-openapi.yml
  format: yaml
  label: Predibase Datasets API
  slug: predibase-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predibase/openapi/predibase-datasets-api-openapi.yml
- filename: predibase-deployments-api-openapi.yml
  format: yaml
  label: Predibase Deployments API
  slug: predibase-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predibase/openapi/predibase-deployments-api-openapi.yml
- filename: predibase-fine-tuning-api-openapi.yml
  format: yaml
  label: Predibase Fine-Tuning API
  slug: predibase-fine-tuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predibase/openapi/predibase-fine-tuning-api-openapi.yml
- filename: predibase-inference-api-openapi.yml
  format: yaml
  label: Predibase Inference API
  slug: predibase-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predibase/openapi/predibase-inference-api-openapi.yml
- filename: predibase-models-api-openapi.yml
  format: yaml
  label: Predibase Models API
  slug: predibase-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predibase/openapi/predibase-models-api-openapi.yml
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
  domain: predibase.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Dec 18 07:19:59 2026 GMT
  host: predibase.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 18 07:19:59 2026 GMT
  host: docs.predibase.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.app.predibase.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Predibase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Predibase, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Predibase
provider_slug: predibase
slug: predibase-domain-security
source_filename: predibase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: predibase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 18 07:19:59 2026 GMT\n  hsts: null\n- host: docs.predibase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 18 07:19:59 2026 GMT\n  hsts: null\n- host: api.app.predibase.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: predibase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/predibase/security/predibase-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- LLM
- Fine-Tuning
- Inference
- LoRA
- Real-Time
---
