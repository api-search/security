---
api_specs:
- filename: caspio-applications-api-openapi.yml
  format: yaml
  label: Caspio Applications API
  slug: caspio-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspio/openapi/caspio-applications-api-openapi.yml
- filename: caspio-authentication-api-openapi.yml
  format: yaml
  label: Caspio Authentication API
  slug: caspio-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspio/openapi/caspio-authentication-api-openapi.yml
- filename: caspio-files-api-openapi.yml
  format: yaml
  label: Caspio Files API
  slug: caspio-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspio/openapi/caspio-files-api-openapi.yml
- filename: caspio-tables-api-openapi.yml
  format: yaml
  label: Caspio Tables API
  slug: caspio-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspio/openapi/caspio-tables-api-openapi.yml
- filename: caspio-tasks-api-openapi.yml
  format: yaml
  label: Caspio Tasks API
  slug: caspio-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspio/openapi/caspio-tasks-api-openapi.yml
- filename: caspio-users-api-openapi.yml
  format: yaml
  label: Caspio Users API
  slug: caspio-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspio/openapi/caspio-users-api-openapi.yml
- filename: caspio-views-api-openapi.yml
  format: yaml
  label: Caspio Views API
  slug: caspio-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspio/openapi/caspio-views-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:sysmonitor@caspio.com"
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: caspio.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
  - stripe
hosts:
- cert_expires: Jan 23 19:29:00 2027 GMT
  host: www.caspio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 11:35:06 2027 GMT
  host: howto.caspio.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Caspio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Caspio, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Caspio
provider_slug: caspio
slug: caspio-domain-security
source_filename: caspio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.caspio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:29:00 2027 GMT\n  hsts: false\n- host: howto.caspio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 11:35:06 2027 GMT\n  hsts: false\ndomains:\n- domain: caspio.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:sysmonitor@caspio.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/caspio/security/caspio-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Low-Code
- No-Code
- Database
- Application Platform
- Cloud Database
- Online Forms
- Workflow Automation
---
