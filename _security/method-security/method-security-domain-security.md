---
api_specs:
- filename: method-security-audit-api-openapi.yml
  format: yaml
  label: Method Security Audit API
  slug: method-security-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-audit-api-openapi.yml
- filename: method-security-auth-api-openapi.yml
  format: yaml
  label: Method Security Auth API
  slug: method-security-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-auth-api-openapi.yml
- filename: method-security-blueprints-api-openapi.yml
  format: yaml
  label: Method Security Blueprints API
  slug: method-security-blueprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-blueprints-api-openapi.yml
- filename: method-security-environments-api-openapi.yml
  format: yaml
  label: Method Security Environments API
  slug: method-security-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-environments-api-openapi.yml
- filename: method-security-issues-api-openapi.yml
  format: yaml
  label: Method Security Issues API
  slug: method-security-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-issues-api-openapi.yml
- filename: method-security-reports-api-openapi.yml
  format: yaml
  label: Method Security Reports API
  slug: method-security-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-reports-api-openapi.yml
- filename: method-security-signals-api-openapi.yml
  format: yaml
  label: Method Security Signals API
  slug: method-security-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-signals-api-openapi.yml
- filename: method-security-skills-api-openapi.yml
  format: yaml
  label: Method Security Skills API
  slug: method-security-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-skills-api-openapi.yml
- filename: method-security-system-api-openapi.yml
  format: yaml
  label: Method Security System API
  slug: method-security-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-system-api-openapi.yml
- filename: method-security-targets-api-openapi.yml
  format: yaml
  label: Method Security Targets API
  slug: method-security-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-targets-api-openapi.yml
- filename: method-security-finding-definitions-api-openapi.yml
  format: yaml
  label: Method Security Finding Definitions API
  slug: method-security-finding-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-finding-definitions-api-openapi.yml
- filename: method-security-findings-api-openapi.yml
  format: yaml
  label: Method Security Findings API
  slug: method-security-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/method-security/openapi/method-security-findings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: method.security
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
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
  domain: method.delivery
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 23 04:13:02 2027 GMT
  host: method.security
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 21:11:33 2027 GMT
  host: docs.method.security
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
- host: your-instance.method.delivery
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Method Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Method Security, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Method Security
provider_slug: method-security
slug: method-security-domain-security
source_filename: method-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: method.security\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:13:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.method.security\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 21:11:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: your-instance.method.delivery\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: method.security\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: method.delivery\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/method-security/security/method-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Security
- Cybersecurity
- Offensive Security
- Exposure Management
- Attack Surface Management
- Vulnerability Management
- Red Team
- AI Agents
- Government
---
