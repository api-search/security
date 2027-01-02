---
api_specs:
- filename: log10-feedback-api-openapi.yml
  format: yaml
  label: Log10 Feedback API
  slug: log10-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/log10/openapi/log10-feedback-api-openapi.yml
- filename: log10-completions-api-openapi.yml
  format: yaml
  label: Log10 Completions API
  slug: log10-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/log10/openapi/log10-completions-api-openapi.yml
- filename: log10-feedback-api-openapi.yml
  format: yaml
  label: Log10 Feedback API
  slug: log10-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/log10/openapi/log10-feedback-api-openapi.yml
- filename: log10-feedbacktasks-api-openapi.yml
  format: yaml
  label: Log10 FeedbackTasks API
  slug: log10-feedbacktasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/log10/openapi/log10-feedbacktasks-api-openapi.yml
- filename: log10-sessions-api-openapi.yml
  format: yaml
  label: Log10 Sessions API
  slug: log10-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/log10/openapi/log10-sessions-api-openapi.yml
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
  dnssec_validated: true
  domain: log10.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 22:34:52 2027 GMT
  host: log10.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: docs.log10.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Log10 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Log10, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Log10
provider_slug: log10
slug: log10-domain-security
source_filename: log10-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: log10.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 22:34:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.log10.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: log10.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/log10/security/log10-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- LLM
- Logging
- Observability
- Evaluation
- Feedback
- Debugging
- LLMOps
- Artificial Intelligence
- Machine Learning
---
