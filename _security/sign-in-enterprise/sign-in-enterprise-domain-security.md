---
api_specs:
- filename: sign-in-enterprise-batches-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Batches API
  slug: sign-in-enterprise-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-batches-api-openapi.yml
- filename: sign-in-enterprise-capacities-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Capacities API
  slug: sign-in-enterprise-capacities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-capacities-api-openapi.yml
- filename: sign-in-enterprise-groupvisits-api-openapi.yml
  format: yaml
  label: Sign In Enterprise GroupVisits API
  slug: sign-in-enterprise-groupvisits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-groupvisits-api-openapi.yml
- filename: sign-in-enterprise-hosts-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Hosts API
  slug: sign-in-enterprise-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-hosts-api-openapi.yml
- filename: sign-in-enterprise-invites-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Invites API
  slug: sign-in-enterprise-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-invites-api-openapi.yml
- filename: sign-in-enterprise-locations-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Locations API
  slug: sign-in-enterprise-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-locations-api-openapi.yml
- filename: sign-in-enterprise-packages-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Packages API
  slug: sign-in-enterprise-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-packages-api-openapi.yml
- filename: sign-in-enterprise-parking-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Parking API
  slug: sign-in-enterprise-parking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-parking-api-openapi.yml
- filename: sign-in-enterprise-registrations-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Registrations API
  slug: sign-in-enterprise-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-registrations-api-openapi.yml
- filename: sign-in-enterprise-users-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Users API
  slug: sign-in-enterprise-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-users-api-openapi.yml
- filename: sign-in-enterprise-watchlists-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Watchlists API
  slug: sign-in-enterprise-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-watchlists-api-openapi.yml
- filename: sign-in-enterprise-audit-logs-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Audit Logs API
  slug: sign-in-enterprise-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-audit-logs-api-openapi.yml
- filename: sign-in-enterprise-email-templates-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Email Templates API
  slug: sign-in-enterprise-email-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-email-templates-api-openapi.yml
- filename: sign-in-enterprise-sign-ins-api-openapi.yml
  format: yaml
  label: Sign In Enterprise Sign Ins API
  slug: sign-in-enterprise-sign-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sign-in-enterprise/openapi/sign-in-enterprise-sign-ins-api-openapi.yml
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
  domain: signinsolutions.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - slack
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
  domain: signinenterprise.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 11 16:07:06 2027 GMT
  host: signinsolutions.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 02:19:13 2027 GMT
  host: developers.signinenterprise.com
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
- cert_expires: Jan 23 19:29:44 2027 GMT
  host: us.tractionguest.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sign In Enterprise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sign In Enterprise, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sign In Enterprise
provider_slug: sign-in-enterprise
slug: sign-in-enterprise-domain-security
source_filename: sign-in-enterprise-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signinsolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:07:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.signinenterprise.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 02:19:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: us.tractionguest.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:29:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: signinsolutions.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: signinenterprise.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sign-in-enterprise/security/sign-in-enterprise-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Vertical Software
- Visitor Management
- Physical Security
- Workplace Experience
- Identity
- Compliance
- Access Control
---
