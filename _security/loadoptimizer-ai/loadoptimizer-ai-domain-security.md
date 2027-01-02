---
api_specs:
- filename: loadoptimizer-ai-health-api-openapi.yml
  format: yaml
  label: LoadOptimizer.ai Health API
  slug: loadoptimizer-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loadoptimizer-ai/openapi/loadoptimizer-ai-health-api-openapi.yml
- filename: loadoptimizer-ai-jobs-api-openapi.yml
  format: yaml
  label: LoadOptimizer.ai Jobs API
  slug: loadoptimizer-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loadoptimizer-ai/openapi/loadoptimizer-ai-jobs-api-openapi.yml
- filename: loadoptimizer-ai-libraries-api-openapi.yml
  format: yaml
  label: LoadOptimizer.ai Libraries API
  slug: loadoptimizer-ai-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loadoptimizer-ai/openapi/loadoptimizer-ai-libraries-api-openapi.yml
- filename: loadoptimizer-ai-saved-loads-api-openapi.yml
  format: yaml
  label: LoadOptimizer.ai Saved loads API
  slug: loadoptimizer-ai-saved-loads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loadoptimizer-ai/openapi/loadoptimizer-ai-saved-loads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: loadoptimizer.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 06:31:57 2027 GMT
  host: www.loadoptimizer.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  7 23:59:59 2027 GMT
  host: api.loadoptimizer.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LoadOptimizer.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LoadOptimizer.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: LoadOptimizer.ai
provider_slug: loadoptimizer-ai
slug: loadoptimizer-ai-domain-security
source_filename: loadoptimizer-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.loadoptimizer.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 06:31:57 2027 GMT\n  hsts: false\n- host: api.loadoptimizer.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: loadoptimizer.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loadoptimizer-ai/security/loadoptimizer-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Logistics
- Artificial Intelligence
- Load Planning
- Optimization
- Shipping
---
