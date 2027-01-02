---
api_specs:
- filename: google-quantum-ai-calibrations-api-openapi.yml
  format: yaml
  label: Google Quantum AI Calibrations API
  slug: google-quantum-ai-calibrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-quantum-ai/openapi/google-quantum-ai-calibrations-api-openapi.yml
- filename: google-quantum-ai-jobs-api-openapi.yml
  format: yaml
  label: Google Quantum AI Jobs API
  slug: google-quantum-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-quantum-ai/openapi/google-quantum-ai-jobs-api-openapi.yml
- filename: google-quantum-ai-processors-api-openapi.yml
  format: yaml
  label: Google Quantum AI Processors API
  slug: google-quantum-ai-processors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-quantum-ai/openapi/google-quantum-ai-processors-api-openapi.yml
- filename: google-quantum-ai-programs-api-openapi.yml
  format: yaml
  label: Google Quantum AI Programs API
  slug: google-quantum-ai-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-quantum-ai/openapi/google-quantum-ai-programs-api-openapi.yml
- filename: google-quantum-ai-reservations-api-openapi.yml
  format: yaml
  label: Google Quantum AI Reservations API
  slug: google-quantum-ai-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-quantum-ai/openapi/google-quantum-ai-reservations-api-openapi.yml
- filename: google-quantum-ai-results-api-openapi.yml
  format: yaml
  label: Google Quantum AI Results API
  slug: google-quantum-ai-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-quantum-ai/openapi/google-quantum-ai-results-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quantumai.google
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tensorflow.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 08:34:09 2027 GMT
  host: www.quantumai.google
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:09 2027 GMT
  host: quantumai.google
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:09 2027 GMT
  host: www.tensorflow.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Google Quantum AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Google Quantum AI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Google Quantum AI
provider_slug: google-quantum-ai
slug: google-quantum-ai-domain-security
source_filename: google-quantum-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quantumai.google\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: quantumai.google\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.tensorflow.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quantumai.google\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: tensorflow.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/google-quantum-ai/security/google-quantum-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Quantum Computing
- Quantum
- Hardware
- NISQ
- Error Correction
- Willow
- Sycamore
- Cirq
- Quantum Engine
- Superconducting Qubits
- Google Cloud
---
