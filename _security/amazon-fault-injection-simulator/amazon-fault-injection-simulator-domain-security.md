---
api_specs:
- filename: amazon-fault-injection-simulator-actions-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Actions API
  slug: amazon-fault-injection-simulator-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-actions-api-openapi.yml
- filename: amazon-fault-injection-simulator-experiment-templates-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Experiment Templates API
  slug: amazon-fault-injection-simulator-experiment-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-experiment-templates-api-openapi.yml
- filename: amazon-fault-injection-simulator-experiments-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Experiments API
  slug: amazon-fault-injection-simulator-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-experiments-api-openapi.yml
- filename: amazon-fault-injection-simulator-safety-levers-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Safety Levers API
  slug: amazon-fault-injection-simulator-safety-levers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-safety-levers-api-openapi.yml
- filename: amazon-fault-injection-simulator-tagging-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Tagging API
  slug: amazon-fault-injection-simulator-tagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-tagging-api-openapi.yml
- filename: amazon-fault-injection-simulator-target-resource-types-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Target Resource Types API
  slug: amazon-fault-injection-simulator-target-resource-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-target-resource-types-api-openapi.yml
- filename: amazon-fault-injection-simulator-operations-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Fault Injection Simulator Operations API
  slug: amazon-fault-injection-simulator-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-operations-api-openapi.yml
- filename: amazon-fault-injection-simulator-targetaccountconfigurations-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Fault Injection Simulator Targetaccountconfigurations API
  slug: amazon-fault-injection-simulator-targetaccountconfigurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-targetaccountconfigurations-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: fis.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon Fault Injection Simulator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Fault Injection Simulator, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Fault Injection Simulator
provider_slug: amazon-fault-injection-simulator
slug: amazon-fault-injection-simulator-domain-security
source_filename: amazon-fault-injection-simulator-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: fis.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-fault-injection-simulator/security/amazon-fault-injection-simulator-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Chaos Engineering
- DevOps
- Resilience Testing
---
