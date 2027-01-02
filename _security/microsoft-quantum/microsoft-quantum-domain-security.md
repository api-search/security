---
api_specs:
- filename: microsoft-quantum-offerings-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum Offerings API
  slug: microsoft-quantum-offerings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-offerings-api-openapi.yml
- filename: microsoft-quantum-operations-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum Operations API
  slug: microsoft-quantum-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-operations-api-openapi.yml
- filename: microsoft-quantum-subscriptions-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum Subscriptions API
  slug: microsoft-quantum-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-subscriptions-api-openapi.yml
- filename: microsoft-quantum-suiteoffers-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum SuiteOffers API
  slug: microsoft-quantum-suiteoffers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-suiteoffers-api-openapi.yml
- filename: microsoft-quantum-workspaces-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum Workspaces API
  slug: microsoft-quantum-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 12:00:55 2027 GMT
  host: quantum.microsoft.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 19:05:38 2027 GMT
  host: azure.microsoft.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microsoft Azure Quantum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Azure Quantum, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Azure Quantum
provider_slug: microsoft-quantum
slug: microsoft-quantum-domain-security
source_filename: microsoft-quantum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: quantum.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 12:00:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: azure.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 19:05:38 2027 GMT\n  hsts: null\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-quantum/security/microsoft-quantum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Quantum
- Quantum Computing
- Microsoft Azure
- Microsoft
- Q#
- QDK
- Resource Estimation
- IonQ
- Quantinuum
- Pasqal
- Rigetti
- Hybrid Quantum
- Fault Tolerance
---
