---
api_specs:
- filename: snackmagic-authentication-api-openapi.yml
  format: yaml
  label: SnackMagic Authentication API
  slug: snackmagic-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snackmagic/openapi/snackmagic-authentication-api-openapi.yml
- filename: snackmagic-automation-management-api-openapi.yml
  format: yaml
  label: SnackMagic Automation management API
  slug: snackmagic-automation-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snackmagic/openapi/snackmagic-automation-management-api-openapi.yml
- filename: snackmagic-order-management-api-openapi.yml
  format: yaml
  label: SnackMagic Order management API
  slug: snackmagic-order-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snackmagic/openapi/snackmagic-order-management-api-openapi.yml
- filename: snackmagic-store-management-api-openapi.yml
  format: yaml
  label: SnackMagic Store management API
  slug: snackmagic-store-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snackmagic/openapi/snackmagic-store-management-api-openapi.yml
- filename: snackmagic-user-management-api-openapi.yml
  format: yaml
  label: SnackMagic User management API
  slug: snackmagic-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snackmagic/openapi/snackmagic-user-management-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:akhil@snackmagic.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: snackmagic.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
- bimi: false
  caa:
  - 0 iodef "mailto:akhil@snackmagic.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bystadium.com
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
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: May 26 14:11:02 2027 GMT
  host: snackmagic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 26 14:11:02 2027 GMT
  host: api.bystadium.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: api.preprod.bystadium.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SnackMagic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SnackMagic, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SnackMagic
provider_slug: snackmagic
slug: snackmagic-domain-security
source_filename: snackmagic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snackmagic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 14:11:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.bystadium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 14:11:02 2027 GMT\n  hsts: null\n- host: api.preprod.bystadium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: snackmagic.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:akhil@snackmagic.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n\
  \  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bystadium.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:akhil@snackmagic.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snackmagic/security/snackmagic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consumer
- Gifting
- Rewards
- Swag
- Snacks
- E-Commerce
- Fulfillment
---
