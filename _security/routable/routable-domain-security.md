---
api_specs:
- filename: routable-companies-api-openapi.yml
  format: yaml
  label: Routable Companies API
  slug: routable-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routable/openapi/routable-companies-api-openapi.yml
- filename: routable-contacts-api-openapi.yml
  format: yaml
  label: Routable Contacts API
  slug: routable-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routable/openapi/routable-contacts-api-openapi.yml
- filename: routable-funding-sources-api-openapi.yml
  format: yaml
  label: Routable Funding Sources API
  slug: routable-funding-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routable/openapi/routable-funding-sources-api-openapi.yml
- filename: routable-payables-api-openapi.yml
  format: yaml
  label: Routable Payables API
  slug: routable-payables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routable/openapi/routable-payables-api-openapi.yml
- filename: routable-payment-methods-api-openapi.yml
  format: yaml
  label: Routable Payment Methods API
  slug: routable-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routable/openapi/routable-payment-methods-api-openapi.yml
- filename: routable-receivables-api-openapi.yml
  format: yaml
  label: Routable Receivables API
  slug: routable-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routable/openapi/routable-receivables-api-openapi.yml
- filename: routable-webhooks-api-openapi.yml
  format: yaml
  label: Routable Webhooks API
  slug: routable-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routable/openapi/routable-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@routable.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: routable.com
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
  - google
  - microsoft
  - postman
  - slack
hosts:
- cert_expires: Feb 26 11:23:26 2027 GMT
  host: www.routable.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 13:17:18 2027 GMT
  host: developers.routable.com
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
  host: api.routable.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Routable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Routable, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Routable
provider_slug: routable
slug: routable-domain-security
source_filename: routable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.routable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:23:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.routable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 13:17:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.routable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: routable.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@routable.com\"\
  \n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/routable/security/routable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Accounts Payable
- Accounts Receivable
- B2B Payments
- Mass Payouts
- Fintech
---
