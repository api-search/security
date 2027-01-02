---
api_specs:
- filename: triton-cuda-shared-memory-api-openapi.yml
  format: yaml
  label: Triton Inference Server CUDA Shared Memory API
  slug: triton-cuda-shared-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triton/openapi/triton-cuda-shared-memory-api-openapi.yml
- filename: triton-health-api-openapi.yml
  format: yaml
  label: Triton Inference Server Health API
  slug: triton-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triton/openapi/triton-health-api-openapi.yml
- filename: triton-inference-api-openapi.yml
  format: yaml
  label: Triton Inference Server Inference API
  slug: triton-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triton/openapi/triton-inference-api-openapi.yml
- filename: triton-logging-api-openapi.yml
  format: yaml
  label: Triton Inference Server Logging API
  slug: triton-logging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triton/openapi/triton-logging-api-openapi.yml
- filename: triton-metrics-api-openapi.yml
  format: yaml
  label: Triton Inference Server Metrics API
  slug: triton-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triton/openapi/triton-metrics-api-openapi.yml
- filename: triton-model-metadata-api-openapi.yml
  format: yaml
  label: Triton Inference Server Model Metadata API
  slug: triton-model-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triton/openapi/triton-model-metadata-api-openapi.yml
- filename: triton-model-repository-api-openapi.yml
  format: yaml
  label: Triton Inference Server Model Repository API
  slug: triton-model-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triton/openapi/triton-model-repository-api-openapi.yml
- filename: triton-server-metadata-api-openapi.yml
  format: yaml
  label: Triton Inference Server Metadata API
  slug: triton-server-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triton/openapi/triton-server-metadata-api-openapi.yml
- filename: triton-statistics-api-openapi.yml
  format: yaml
  label: Triton Inference Server Statistics API
  slug: triton-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triton/openapi/triton-statistics-api-openapi.yml
- filename: triton-system-shared-memory-api-openapi.yml
  format: yaml
  label: Triton Inference Server System Shared Memory API
  slug: triton-system-shared-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triton/openapi/triton-system-shared-memory-api-openapi.yml
- filename: triton-trace-api-openapi.yml
  format: yaml
  label: Triton Inference Server Trace API
  slug: triton-trace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triton/openapi/triton-trace-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nvidia.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 13 23:59:59 2027 GMT
  host: www.nvidia.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Triton Inference Server Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Triton Inference Server, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Triton Inference Server
provider_slug: triton
slug: triton-domain-security
source_filename: triton-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nvidia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: nvidia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/triton/security/triton-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Deep Learning
- Inference
- Machine Learning
- Model Serving
- NVIDIA
- Open Source
---
