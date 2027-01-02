---
api_specs:
- filename: aporia-api-reference-openapi-generated.yml
  format: yaml
  label: Aporia api reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aporia/openapi/_ae-authored/aporia-api-reference-openapi-generated.yml
- filename: aporia-dataprime-openapi-generated.yml
  format: yaml
  label: Aporia dataprime API
  slug: dataprime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aporia/openapi/_ae-authored/aporia-dataprime-openapi-generated.yml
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
  domain: aporia.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coralogix.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
  - stripe
  - zoom
hosts:
- host: www.aporia.com
  https: false
  https_record:
    present: false
- cert_expires: Mar  5 18:10:35 2027 GMT
  host: coralogix.com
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
- cert_expires: Mar  5 18:10:35 2027 GMT
  host: api.eu2.coralogix.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aporia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aporia, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Aporia
provider_slug: aporia
slug: aporia-domain-security
source_filename: aporia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aporia.com\n  https_record:\n    present: false\n  https: false\n- host: coralogix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:10:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.eu2.coralogix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:10:35 2027 GMT\n  hsts: null\ndomains:\n- domain: aporia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: coralogix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - slack\n  - stripe\n  - zoom\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aporia/security/aporia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Guardrails
- ML Observability
- LLM Monitoring
- Coralogix
- Acquired
- Hallucination Detection
- Policy Enforcement
---
