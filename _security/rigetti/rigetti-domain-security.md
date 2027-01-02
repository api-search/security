---
api_specs:
- filename: rigetti-account-api-openapi.yml
  format: yaml
  label: Rigetti Computing Account API
  slug: rigetti-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti/openapi/rigetti-account-api-openapi.yml
- filename: rigetti-authentication-api-openapi.yml
  format: yaml
  label: Rigetti Computing Authentication API
  slug: rigetti-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti/openapi/rigetti-authentication-api-openapi.yml
- filename: rigetti-clientapplications-api-openapi.yml
  format: yaml
  label: Rigetti Computing Client Applications API
  slug: rigetti-clientapplications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti/openapi/rigetti-clientapplications-api-openapi.yml
- filename: rigetti-endpoints-api-openapi.yml
  format: yaml
  label: Rigetti Computing Endpoints API
  slug: rigetti-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti/openapi/rigetti-endpoints-api-openapi.yml
- filename: rigetti-engagements-api-openapi.yml
  format: yaml
  label: Rigetti Computing Engagements API
  slug: rigetti-engagements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti/openapi/rigetti-engagements-api-openapi.yml
- filename: rigetti-quantumprocessors-api-openapi.yml
  format: yaml
  label: Rigetti Computing Quantum Processors API
  slug: rigetti-quantumprocessors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti/openapi/rigetti-quantumprocessors-api-openapi.yml
- filename: rigetti-reservations-api-openapi.yml
  format: yaml
  label: Rigetti Computing Reservations API
  slug: rigetti-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti/openapi/rigetti-reservations-api-openapi.yml
- filename: rigetti-rigetti-qcs-api-api-openapi.yml
  format: yaml
  label: Rigetti Computing Rigetti QCS API
  slug: rigetti-rigetti-qcs-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti/openapi/rigetti-rigetti-qcs-api-api-openapi.yml
- filename: rigetti-health-check-api-openapi.yml
  format: yaml
  label: Rigetti Computing Health Check API
  slug: rigetti-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti/openapi/rigetti-health-check-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:postmaster@rigetti.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rigetti.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar 16 19:40:59 2027 GMT
  host: www.rigetti.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: docs.rigetti.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: docs.api.qcs.rigetti.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rigetti Computing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rigetti Computing, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rigetti Computing
provider_slug: rigetti
slug: rigetti-domain-security
source_filename: rigetti-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rigetti.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 19:40:59 2027 GMT\n  hsts: null\n- host: docs.rigetti.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.api.qcs.rigetti.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rigetti.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:postmaster@rigetti.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rigetti/security/rigetti-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Quantum Computing
- Superconducting Qubits
- Quantum Cloud Services
- QCS
- QPU
- Quil
- PY Quil
- NISQ
- Fault-Tolerant Quantum Computing
- Quantum-Classical Hybrid
- Public Company
- Quantum Cloud
- Developer Tools
- SDK
- Scientific Computing
- Deep Tech
---
