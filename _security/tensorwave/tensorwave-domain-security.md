---
api_specs:
- filename: tensorwave-generate-api-openapi.yml
  format: yaml
  label: TensorWave Generate API
  slug: tensorwave-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorwave/openapi/tensorwave-generate-api-openapi.yml
- filename: tensorwave-health-api-openapi.yml
  format: yaml
  label: TensorWave Health API
  slug: tensorwave-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorwave/openapi/tensorwave-health-api-openapi.yml
- filename: tensorwave-openai-api-openapi.yml
  format: yaml
  label: TensorWave Open AI API
  slug: tensorwave-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorwave/openapi/tensorwave-openai-api-openapi.yml
- filename: tensorwave-slurm-api-openapi.yml
  format: yaml
  label: TensorWave Slurm API
  slug: tensorwave-slurm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorwave/openapi/tensorwave-slurm-api-openapi.yml
- filename: tensorwave-training-api-openapi.yml
  format: yaml
  label: TensorWave Training API
  slug: tensorwave-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorwave/openapi/tensorwave-training-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tensorwave.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scalarlm.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 03:41:42 2027 GMT
  host: tensorwave.com
  hsts: true
  hsts_max_age: 5184000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: www.scalarlm.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''www.scalarl'
- cert_expires: Jan 26 11:31:24 2027 GMT
  host: gpt-oss.cray-lm.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TensorWave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TensorWave, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: TensorWave
provider_slug: tensorwave
slug: tensorwave-domain-security
source_filename: tensorwave-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tensorwave.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 03:41:42 2027 GMT\n  hsts: true\n  hsts_max_age: 5184000\n- host: www.scalarlm.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''www.scalarl'\n  hsts: null\n- host: gpt-oss.cray-lm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 11:31:24 2027 GMT\n  hsts: null\ndomains:\n- domain: tensorwave.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  - atlassian\n\
  \  - docusign\n  - facebook\n  - google\n  - hubspot\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: scalarlm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tensorwave/security/tensorwave-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Cloud Computing
- GPU
- Infrastructure
- Inference
- Model Training
- High Performance Computing
- Data Center
---
