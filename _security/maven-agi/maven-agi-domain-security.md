---
api_specs:
- filename: maven-agi-actions-api-openapi.yml
  format: yaml
  label: Maven AGI Actions API
  slug: maven-agi-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maven-agi/openapi/maven-agi-actions-api-openapi.yml
- filename: maven-agi-agents-api-openapi.yml
  format: yaml
  label: Maven AGI Agents API
  slug: maven-agi-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maven-agi/openapi/maven-agi-agents-api-openapi.yml
- filename: maven-agi-analytics-api-openapi.yml
  format: yaml
  label: Maven AGI Analytics API
  slug: maven-agi-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maven-agi/openapi/maven-agi-analytics-api-openapi.yml
- filename: maven-agi-app-settings-api-openapi.yml
  format: yaml
  label: Maven AGI App Settings API
  slug: maven-agi-app-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maven-agi/openapi/maven-agi-app-settings-api-openapi.yml
- filename: maven-agi-conversations-api-openapi.yml
  format: yaml
  label: Maven AGI Conversations API
  slug: maven-agi-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maven-agi/openapi/maven-agi-conversations-api-openapi.yml
- filename: maven-agi-events-api-openapi.yml
  format: yaml
  label: Maven AGI Events API
  slug: maven-agi-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maven-agi/openapi/maven-agi-events-api-openapi.yml
- filename: maven-agi-knowledge-api-openapi.yml
  format: yaml
  label: Maven AGI Knowledge API
  slug: maven-agi-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maven-agi/openapi/maven-agi-knowledge-api-openapi.yml
- filename: maven-agi-triggers-api-openapi.yml
  format: yaml
  label: Maven AGI Triggers API
  slug: maven-agi-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maven-agi/openapi/maven-agi-triggers-api-openapi.yml
- filename: maven-agi-users-api-openapi.yml
  format: yaml
  label: Maven AGI Users API
  slug: maven-agi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maven-agi/openapi/maven-agi-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mavenagi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mavenagi-apis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 16:57:42 2027 GMT
  host: www.mavenagi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 20:09:35 2027 GMT
  host: docs.mavenagi.com
  hsts: null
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
- cert_expires: Feb 21 21:49:47 2027 GMT
  host: www.mavenagi-apis.com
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
name: Maven AGI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maven AGI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Maven AGI
provider_slug: maven-agi
slug: maven-agi-domain-security
source_filename: maven-agi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mavenagi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:57:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.mavenagi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 20:09:35 2027 GMT\n  hsts: null\n- host: www.mavenagi-apis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:49:47 2027 GMT\n  hsts: null\ndomains:\n- domain: mavenagi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n\
  \  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mavenagi-apis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maven-agi/security/maven-agi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Agents
- Customer Service
- Customer Experience
- Conversational AI
- Knowledge
---
