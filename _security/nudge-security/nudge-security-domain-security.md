---
api_specs:
- filename: nudge-security-accounts-api-openapi.yml
  format: yaml
  label: Nudge Security Accounts API
  slug: nudge-security-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudge-security/openapi/nudge-security-accounts-api-openapi.yml
- filename: nudge-security-app-integrations-api-openapi.yml
  format: yaml
  label: Nudge Security App Integrations API
  slug: nudge-security-app-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudge-security/openapi/nudge-security-app-integrations-api-openapi.yml
- filename: nudge-security-apps-api-openapi.yml
  format: yaml
  label: Nudge Security Apps API
  slug: nudge-security-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudge-security/openapi/nudge-security-apps-api-openapi.yml
- filename: nudge-security-events-api-openapi.yml
  format: yaml
  label: Nudge Security Events API
  slug: nudge-security-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudge-security/openapi/nudge-security-events-api-openapi.yml
- filename: nudge-security-fields-api-openapi.yml
  format: yaml
  label: Nudge Security Fields API
  slug: nudge-security-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudge-security/openapi/nudge-security-fields-api-openapi.yml
- filename: nudge-security-findings-api-openapi.yml
  format: yaml
  label: Nudge Security Findings API
  slug: nudge-security-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudge-security/openapi/nudge-security-findings-api-openapi.yml
- filename: nudge-security-labels-api-openapi.yml
  format: yaml
  label: Nudge Security Labels API
  slug: nudge-security-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudge-security/openapi/nudge-security-labels-api-openapi.yml
- filename: nudge-security-notifications-api-openapi.yml
  format: yaml
  label: Nudge Security Notifications API
  slug: nudge-security-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudge-security/openapi/nudge-security-notifications-api-openapi.yml
- filename: nudge-security-oauth-grants-api-openapi.yml
  format: yaml
  label: Nudge Security OAuth Grants API
  slug: nudge-security-oauth-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudge-security/openapi/nudge-security-oauth-grants-api-openapi.yml
- filename: nudge-security-user-groups-api-openapi.yml
  format: yaml
  label: Nudge Security User Groups API
  slug: nudge-security-user-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudge-security/openapi/nudge-security-user-groups-api-openapi.yml
- filename: nudge-security-users-api-openapi.yml
  format: yaml
  label: Nudge Security Users API
  slug: nudge-security-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudge-security/openapi/nudge-security-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nudgesecurity.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - zendesk
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nudgesecurity.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - zoom
hosts:
- cert_expires: Feb 26 04:04:06 2027 GMT
  host: www.nudgesecurity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: help.nudgesecurity.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: api.nudgesecurity.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nudge Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nudge Security, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nudge Security
provider_slug: nudge-security
slug: nudge-security-domain-security
source_filename: nudge-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nudgesecurity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:04:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.nudgesecurity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: false\n- host: api.nudgesecurity.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nudgesecurity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - zendesk\n\
  \  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nudgesecurity.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - zoom\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nudge-security/security/nudge-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity and Access Management
- AI Security
- Compliance
- Governance
- OAuth
- SaaS Management
- SaaS Security
- Security
- Shadow IT
- SSPM
- Authentication
---
