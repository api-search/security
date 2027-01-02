---
api_specs:
- filename: windstream-holdings-agents-api-openapi.yml
  format: yaml
  label: Windstream Holdings Agents API
  slug: windstream-holdings-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windstream-holdings/openapi/windstream-holdings-agents-api-openapi.yml
- filename: windstream-holdings-auto-attendants-api-openapi.yml
  format: yaml
  label: Windstream Holdings Auto Attendants API
  slug: windstream-holdings-auto-attendants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windstream-holdings/openapi/windstream-holdings-auto-attendants-api-openapi.yml
- filename: windstream-holdings-calls-api-openapi.yml
  format: yaml
  label: Windstream Holdings Calls API
  slug: windstream-holdings-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windstream-holdings/openapi/windstream-holdings-calls-api-openapi.yml
- filename: windstream-holdings-extensions-api-openapi.yml
  format: yaml
  label: Windstream Holdings Extensions API
  slug: windstream-holdings-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windstream-holdings/openapi/windstream-holdings-extensions-api-openapi.yml
- filename: windstream-holdings-products-api-openapi.yml
  format: yaml
  label: Windstream Holdings Products API
  slug: windstream-holdings-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windstream-holdings/openapi/windstream-holdings-products-api-openapi.yml
- filename: windstream-holdings-roles-api-openapi.yml
  format: yaml
  label: Windstream Holdings Roles API
  slug: windstream-holdings-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windstream-holdings/openapi/windstream-holdings-roles-api-openapi.yml
- filename: windstream-holdings-system-api-openapi.yml
  format: yaml
  label: Windstream Holdings System API
  slug: windstream-holdings-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windstream-holdings/openapi/windstream-holdings-system-api-openapi.yml
- filename: windstream-holdings-tenants-api-openapi.yml
  format: yaml
  label: Windstream Holdings Tenants API
  slug: windstream-holdings-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windstream-holdings/openapi/windstream-holdings-tenants-api-openapi.yml
- filename: windstream-holdings-users-api-openapi.yml
  format: yaml
  label: Windstream Holdings Users API
  slug: windstream-holdings-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/windstream-holdings/openapi/windstream-holdings-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: windstreamenterprise.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uniti.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - microsoft
  - openai
  - postman
  - twilio
hosts:
- cert_expires: Mar  1 17:09:09 2027 GMT
  host: www.windstreamenterprise.com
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
- cert_expires: Feb 11 12:55:07 2027 GMT
  host: api.solutions.uniti.com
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
- host: webadmin.windstreamenterprise.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Windstream Holdings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Windstream Holdings, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Windstream Holdings
provider_slug: windstream-holdings
slug: windstream-holdings-domain-security
source_filename: windstream-holdings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.windstreamenterprise.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:09:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.solutions.uniti.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:55:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: webadmin.windstreamenterprise.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: windstreamenterprise.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: uniti.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - postman\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/windstream-holdings/security/windstream-holdings-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Broadband
- Contact Center
- Managed Service
- Network Communications
- SD-WAN
- Telecommunications
- UCaaS
- Unified Communications
- Fortune 500
---
