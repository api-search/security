---
api_specs:
- filename: classy-org-authentication-api-openapi.yml
  format: yaml
  label: Classy Authentication API
  slug: classy-org-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classy-org/openapi/classy-org-authentication-api-openapi.yml
- filename: classy-org-campaigns-api-openapi.yml
  format: yaml
  label: Classy Campaigns API
  slug: classy-org-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classy-org/openapi/classy-org-campaigns-api-openapi.yml
- filename: classy-org-designations-api-openapi.yml
  format: yaml
  label: Classy Designations API
  slug: classy-org-designations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classy-org/openapi/classy-org-designations-api-openapi.yml
- filename: classy-org-fundraising-pages-api-openapi.yml
  format: yaml
  label: Classy Fundraising Pages API
  slug: classy-org-fundraising-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classy-org/openapi/classy-org-fundraising-pages-api-openapi.yml
- filename: classy-org-fundraising-teams-api-openapi.yml
  format: yaml
  label: Classy Fundraising Teams API
  slug: classy-org-fundraising-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classy-org/openapi/classy-org-fundraising-teams-api-openapi.yml
- filename: classy-org-members-api-openapi.yml
  format: yaml
  label: Classy Members API
  slug: classy-org-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classy-org/openapi/classy-org-members-api-openapi.yml
- filename: classy-org-organizations-api-openapi.yml
  format: yaml
  label: Classy Organizations API
  slug: classy-org-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classy-org/openapi/classy-org-organizations-api-openapi.yml
- filename: classy-org-recurring-donation-plans-api-openapi.yml
  format: yaml
  label: Classy Recurring Donation Plans API
  slug: classy-org-recurring-donation-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classy-org/openapi/classy-org-recurring-donation-plans-api-openapi.yml
- filename: classy-org-supporters-api-openapi.yml
  format: yaml
  label: Classy Supporters API
  slug: classy-org-supporters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classy-org/openapi/classy-org-supporters-api-openapi.yml
- filename: classy-org-transactions-api-openapi.yml
  format: yaml
  label: Classy Transactions API
  slug: classy-org-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classy-org/openapi/classy-org-transactions-api-openapi.yml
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
  domain: classy.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - stripe
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gofundme.com
  mta_sts: false
  mx: 7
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
  - facebook
  - globalsign
  - google
  - microsoft
  - openai
  - stripe
  - twilio
hosts:
- cert_expires: Feb  7 06:09:10 2027 GMT
  host: www.classy.org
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
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: developers.gofundme.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 06:09:10 2027 GMT
  host: api.classy.org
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
name: Classy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Classy, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Classy
provider_slug: classy-org
slug: classy-org-domain-security
source_filename: classy-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.classy.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:09:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.gofundme.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.classy.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:09:10 2027 GMT\n  hsts: null\ndomains:\n- domain: classy.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n\
  \  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gofundme.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  - stripe\n  - twilio\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/classy-org/security/classy-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Non-Profit
- Fundraising
- Donations
- Peer-to-Peer
- Philanthropy
- Payments
- GoFundMe Pro
---
