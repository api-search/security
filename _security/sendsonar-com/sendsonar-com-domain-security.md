---
api_specs:
- filename: sendsonar-com-accounts-api-openapi.yml
  format: yaml
  label: Sonar Accounts API
  slug: sendsonar-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-accounts-api-openapi.yml
- filename: sendsonar-com-campaigns-api-openapi.yml
  format: yaml
  label: Sonar Campaigns API
  slug: sendsonar-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-campaigns-api-openapi.yml
- filename: sendsonar-com-conversations-api-openapi.yml
  format: yaml
  label: Sonar Conversations API
  slug: sendsonar-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-conversations-api-openapi.yml
- filename: sendsonar-com-customers-api-openapi.yml
  format: yaml
  label: Sonar Customers API
  slug: sendsonar-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-customers-api-openapi.yml
- filename: sendsonar-com-events-api-openapi.yml
  format: yaml
  label: Sonar Events API
  slug: sendsonar-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-events-api-openapi.yml
- filename: sendsonar-com-messages-api-openapi.yml
  format: yaml
  label: Sonar Messages API
  slug: sendsonar-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-messages-api-openapi.yml
- filename: sendsonar-com-phone-numbers-api-openapi.yml
  format: yaml
  label: Sonar Phone Numbers API
  slug: sendsonar-com-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-phone-numbers-api-openapi.yml
- filename: sendsonar-com-roles-api-openapi.yml
  format: yaml
  label: Sonar Roles API
  slug: sendsonar-com-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-roles-api-openapi.yml
- filename: sendsonar-com-users-api-openapi.yml
  format: yaml
  label: Sonar Users API
  slug: sendsonar-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-users-api-openapi.yml
- filename: sendsonar-com-webhooks-api-openapi.yml
  format: yaml
  label: Sonar Webhooks API
  slug: sendsonar-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendsonar-com/openapi/sendsonar-com-webhooks-api-openapi.yml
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
  domain: sendsonar.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  8 23:59:59 2027 GMT
  host: sendsonar.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 17:03:02 2027 GMT
  host: docs.sendsonar.com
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
- cert_expires: May  8 23:59:59 2027 GMT
  host: www.sendsonar.com
  hsts: true
  hsts_max_age: 63072000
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
name: Sonar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sonar, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Sonar
provider_slug: sendsonar-com
slug: sendsonar-com-domain-security
source_filename: sendsonar-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendsonar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sendsonar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:03:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.sendsonar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sendsonar.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendsonar-com/security/sendsonar-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- SMS
- Messaging
- Sales
- Automation
---
