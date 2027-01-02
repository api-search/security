---
api_specs:
- filename: coreweave-freshdesk-api-openapi.yml
  format: yaml
  label: CoreWeave Freshdesk API
  slug: coreweave-freshdesk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coreweave/openapi/coreweave-freshdesk-api-openapi.yml
- filename: coreweave-healthz-api-openapi.yml
  format: yaml
  label: CoreWeave Healthz API
  slug: coreweave-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coreweave/openapi/coreweave-healthz-api-openapi.yml
- filename: coreweave-reconcile-api-openapi.yml
  format: yaml
  label: CoreWeave Reconcile API
  slug: coreweave-reconcile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coreweave/openapi/coreweave-reconcile-api-openapi.yml
- filename: coreweave-webhooks-api-openapi.yml
  format: yaml
  label: CoreWeave Webhooks API
  slug: coreweave-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coreweave/openapi/coreweave-webhooks-api-openapi.yml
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
  domain: coreweave.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 15 13:48:16 2027 GMT
  host: www.coreweave.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  5 04:58:18 2027 GMT
  host: cloud.coreweave.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 14:32:33 2027 GMT
  host: docs.coreweave.com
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
name: CoreWeave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CoreWeave, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CoreWeave
provider_slug: coreweave
slug: coreweave-domain-security
source_filename: coreweave-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.coreweave.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 13:48:16 2027 GMT\n  hsts: false\n- host: cloud.coreweave.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 04:58:18 2027 GMT\n  hsts: false\n- host: docs.coreweave.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:32:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: coreweave.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n\
  \  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coreweave/security/coreweave-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Cloud
- GPU
- HPC
- Inference
- Kubernetes
- Machine Learning
- Storage
- Data Center
---
