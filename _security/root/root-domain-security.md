---
api_specs:
- filename: root-applications-api-openapi.yml
  format: yaml
  label: Root Insurance Applications API
  slug: root-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-applications-api-openapi.yml
- filename: root-calls-api-openapi.yml
  format: yaml
  label: Root Insurance Calls API
  slug: root-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-calls-api-openapi.yml
- filename: root-claims-api-openapi.yml
  format: yaml
  label: Root Insurance Claims API
  slug: root-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-claims-api-openapi.yml
- filename: root-complaints-api-openapi.yml
  format: yaml
  label: Root Insurance Complaints API
  slug: root-complaints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-complaints-api-openapi.yml
- filename: root-data-exports-api-openapi.yml
  format: yaml
  label: Root Insurance Data exports API
  slug: root-data-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-data-exports-api-openapi.yml
- filename: root-embed-api-openapi.yml
  format: yaml
  label: Root Insurance Embed API
  slug: root-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-embed-api-openapi.yml
- filename: root-files-api-openapi.yml
  format: yaml
  label: Root Insurance Files API
  slug: root-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-files-api-openapi.yml
- filename: root-leads-api-openapi.yml
  format: yaml
  label: Root Insurance Leads API
  slug: root-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-leads-api-openapi.yml
- filename: root-notifications-api-openapi.yml
  format: yaml
  label: Root Insurance Notifications API
  slug: root-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-notifications-api-openapi.yml
- filename: root-payment-methods-api-openapi.yml
  format: yaml
  label: Root Insurance Payment Methods API
  slug: root-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-payment-methods-api-openapi.yml
- filename: root-payments-api-openapi.yml
  format: yaml
  label: Root Insurance Payments API
  slug: root-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-payments-api-openapi.yml
- filename: root-policies-api-openapi.yml
  format: yaml
  label: Root Insurance Policies API
  slug: root-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-policies-api-openapi.yml
- filename: root-policyholders-api-openapi.yml
  format: yaml
  label: Root Insurance Policyholders API
  slug: root-policyholders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-policyholders-api-openapi.yml
- filename: root-quotes-api-openapi.yml
  format: yaml
  label: Root Insurance Quotes API
  slug: root-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-quotes-api-openapi.yml
- filename: root-secret-keys-api-openapi.yml
  format: yaml
  label: Root Insurance Secret keys API
  slug: root-secret-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-secret-keys-api-openapi.yml
- filename: root-webhooks-api-openapi.yml
  format: yaml
  label: Root Insurance Webhooks API
  slug: root-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-webhooks-api-openapi.yml
- filename: root-datastores-api-openapi.yml
  format: yaml
  label: Root Insurance Datastores API
  slug: root-datastores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/root/openapi/root-datastores-api-openapi.yml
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
  domain: joinroot.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: May 21 23:59:59 2027 GMT
  host: www.joinroot.com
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
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: root-bind-api.readme.io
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
- host: production.joinroot.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Root Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Root Insurance, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Root Insurance
provider_slug: root
slug: root-domain-security
source_filename: root-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.joinroot.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: root-bind-api.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: production.joinroot.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: joinroot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - twilio\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/root/security/root-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Auto Insurance
- Telematics
- Embedded Insurance
- Policy Administration
- Claims
- Usage-Based Insurance
- Insurtech
---
