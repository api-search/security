---
api_specs:
- filename: parea-parea-api-openapi.yml
  format: yaml
  label: Parea AI Parea API
  slug: parea-parea-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parea/openapi/parea-parea-api-openapi.yml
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
  domain: parea.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - k8s-ingressn-ingressn-472382be57-0670a6c5b5c3bb3f.elb.us-east-2.amazonaws.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: onporter.run
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 21 18:49:08 2027 GMT
  host: www.parea.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 03:17:14 2027 GMT
  host: docs.parea.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: parea-ai-backend-us-9ac16cdbc7a7b006.onporter.run
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Parea AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parea AI, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Parea AI
provider_slug: parea
slug: parea-domain-security
source_filename: parea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.parea.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 18:49:08 2027 GMT\n  hsts: null\n- host: docs.parea.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 03:17:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: parea-ai-backend-us-9ac16cdbc7a7b006.onporter.run\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: parea.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: onporter.run\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - k8s-ingressn-ingressn-472382be57-0670a6c5b5c3bb3f.elb.us-east-2.amazonaws.com.\n\
  \  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parea/security/parea-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- LLM
- Evaluation
- Observability
- Testing
- Prompt Management
- AI Engineering
- Machine Learning
- Tracing
- Experimentation
- Human Feedback
---
