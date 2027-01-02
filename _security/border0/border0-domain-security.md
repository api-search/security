---
api_specs:
- filename: border0-audit-actions-api-openapi.yml
  format: yaml
  label: Border0 Audit Actions API
  slug: border0-audit-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-audit-actions-api-openapi.yml
- filename: border0-client-api-openapi.yml
  format: yaml
  label: Border0 Client API
  slug: border0-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-client-api-openapi.yml
- filename: border0-connect-api-openapi.yml
  format: yaml
  label: Border0 Connect API
  slug: border0-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-connect-api-openapi.yml
- filename: border0-login-api-openapi.yml
  format: yaml
  label: Border0 Login API
  slug: border0-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-login-api-openapi.yml
- filename: border0-mtls-ca-api-openapi.yml
  format: yaml
  label: Border0 Mtls-Ca API
  slug: border0-mtls-ca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-mtls-ca-api-openapi.yml
- filename: border0-organization-api-openapi.yml
  format: yaml
  label: Border0 Organization API
  slug: border0-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-organization-api-openapi.yml
- filename: border0-organizations-api-openapi.yml
  format: yaml
  label: Border0 Organizations API
  slug: border0-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-organizations-api-openapi.yml
- filename: border0-policies-api-openapi.yml
  format: yaml
  label: Border0 Policies API
  slug: border0-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-policies-api-openapi.yml
- filename: border0-policy-api-openapi.yml
  format: yaml
  label: Border0 Policy API
  slug: border0-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-policy-api-openapi.yml
- filename: border0-session-api-openapi.yml
  format: yaml
  label: Border0 Session API
  slug: border0-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-session-api-openapi.yml
- filename: border0-sessions-api-openapi.yml
  format: yaml
  label: Border0 Sessions API
  slug: border0-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-sessions-api-openapi.yml
- filename: border0-socket-api-openapi.yml
  format: yaml
  label: Border0 Socket API
  slug: border0-socket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-socket-api-openapi.yml
- filename: border0-stats-api-openapi.yml
  format: yaml
  label: Border0 Stats API
  slug: border0-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-stats-api-openapi.yml
- filename: border0-user-api-openapi.yml
  format: yaml
  label: Border0 User API
  slug: border0-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-user-api-openapi.yml
- filename: border0-users-api-openapi.yml
  format: yaml
  label: Border0 Users API
  slug: border0-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/border0/openapi/border0-users-api-openapi.yml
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
  domain: border0.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 04:33:44 2027 GMT
  host: www.border0.com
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
- cert_expires: Jan 23 07:57:38 2027 GMT
  host: docs.border0.com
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
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: api.border0.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Border0 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Border0, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Border0
provider_slug: border0
slug: border0-domain-security
source_filename: border0-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.border0.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:33:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.border0.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 07:57:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.border0.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: border0.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/border0/security/border0-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Zero Trust
- Network Access
- Security
- Identity and Access Management
- Infrastructure
- VPN
- SSH
- Database
- Kubernetes
- Company
---
