---
api_specs:
- filename: valimail-accounts-api-openapi.yml
  format: yaml
  label: Valimail Accounts API
  slug: valimail-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-accounts-api-openapi.yml
- filename: valimail-authentication-api-openapi.yml
  format: yaml
  label: Valimail Authentication API
  slug: valimail-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-authentication-api-openapi.yml
- filename: valimail-dkims-by-domain-api-openapi.yml
  format: yaml
  label: Valimail DKIMs by Domain API
  slug: valimail-dkims-by-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-dkims-by-domain-api-openapi.yml
- filename: valimail-dkims-by-sender-api-openapi.yml
  format: yaml
  label: Valimail DKIMs by Sender API
  slug: valimail-dkims-by-sender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-dkims-by-sender-api-openapi.yml
- filename: valimail-domains-api-openapi.yml
  format: yaml
  label: Valimail Domains API
  slug: valimail-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-domains-api-openapi.yml
- filename: valimail-mta-sts-policy-api-openapi.yml
  format: yaml
  label: Valimail MTA-STS Policy API
  slug: valimail-mta-sts-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-mta-sts-policy-api-openapi.yml
- filename: valimail-mta-sts-policy-reports-api-openapi.yml
  format: yaml
  label: Valimail MTA-STS Policy Reports API
  slug: valimail-mta-sts-policy-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-mta-sts-policy-reports-api-openapi.yml
- filename: valimail-netblocks-api-openapi.yml
  format: yaml
  label: Valimail Netblocks API
  slug: valimail-netblocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-netblocks-api-openapi.yml
- filename: valimail-portfolios-api-openapi.yml
  format: yaml
  label: Valimail Portfolios API
  slug: valimail-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-portfolios-api-openapi.yml
- filename: valimail-scim-api-openapi.yml
  format: yaml
  label: Valimail SCIM API
  slug: valimail-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-scim-api-openapi.yml
- filename: valimail-senders-api-openapi.yml
  format: yaml
  label: Valimail Senders API
  slug: valimail-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-senders-api-openapi.yml
- filename: valimail-sso-api-openapi.yml
  format: yaml
  label: Valimail SSO API
  slug: valimail-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-sso-api-openapi.yml
- filename: valimail-tls-configuration-api-openapi.yml
  format: yaml
  label: Valimail TLS Configuration API
  slug: valimail-tls-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-tls-configuration-api-openapi.yml
- filename: valimail-users-api-openapi.yml
  format: yaml
  label: Valimail Users API
  slug: valimail-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-users-api-openapi.yml
- filename: valimail-webhooks-api-openapi.yml
  format: yaml
  label: Valimail Webhooks API
  slug: valimail-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-webhooks-api-openapi.yml
- filename: valimail-senders-reports-api-openapi.yml
  format: yaml
  label: Valimail Senders Reports API
  slug: valimail-senders-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-senders-reports-api-openapi.yml
- filename: valimail-teams-api-openapi.yml
  format: yaml
  label: Valimail Teams API
  slug: valimail-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valimail/openapi/valimail-teams-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: valimail.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - stripe
  - twilio
hosts:
- cert_expires: Jun 24 23:59:59 2027 GMT
  host: www.valimail.com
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
- cert_expires: Jun 22 00:43:51 2027 GMT
  host: app.valimail.com
  hsts: true
  hsts_max_age: 63113904
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 15:17:30 2027 GMT
  host: support.valimail.com
  hsts: true
  hsts_max_age: 15552000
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
name: Valimail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Valimail, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Valimail
provider_slug: valimail
slug: valimail-domain-security
source_filename: valimail-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.valimail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.valimail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 00:43:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63113904\n- host: support.valimail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:17:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: valimail.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/valimail/security/valimail-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Authentication
- DMARC
- Email Security
- SPF
- DKIM
- BIMI
- MTA-STS
- Anti-Phishing
- Deliverability
- Cybersecurity
---
