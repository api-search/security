---
api_specs:
- filename: lakera-policies-api-openapi.yml
  format: yaml
  label: Lakera Policies API
  slug: lakera-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakera/openapi/lakera-policies-api-openapi.yml
- filename: lakera-analytics-api-openapi.yml
  format: yaml
  label: Lakera Analytics API
  slug: lakera-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakera/openapi/lakera-analytics-api-openapi.yml
- filename: lakera-logs-api-openapi.yml
  format: yaml
  label: Lakera Logs API
  slug: lakera-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakera/openapi/lakera-logs-api-openapi.yml
- filename: lakera-projects-api-openapi.yml
  format: yaml
  label: Lakera Projects API
  slug: lakera-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakera/openapi/lakera-projects-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lakera.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - openai
hosts:
- cert_expires: Mar  7 07:02:49 2027 GMT
  host: www.lakera.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 16:15:21 2027 GMT
  host: docs.lakera.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 17:38:53 2027 GMT
  host: gandalf.lakera.ai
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
name: Lakera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lakera, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lakera
provider_slug: lakera
slug: lakera-domain-security
source_filename: lakera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lakera.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:02:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.lakera.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 16:15:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: gandalf.lakera.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 17:38:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lakera.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\
  \n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lakera/security/lakera-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Security
- LLM Security
- Prompt Injection
- Guardrails
- Red Teaming
- Generative AI
---
