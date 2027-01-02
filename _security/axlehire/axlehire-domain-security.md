---
api_specs:
- filename: axlehire-assignment-information-api-openapi.yml
  format: yaml
  label: AxleHire (Jitsu) Assignment Information API
  slug: axlehire-assignment-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axlehire/openapi/axlehire-assignment-information-api-openapi.yml
- filename: axlehire-driver-information-api-openapi.yml
  format: yaml
  label: AxleHire (Jitsu) Driver Information API
  slug: axlehire-driver-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axlehire/openapi/axlehire-driver-information-api-openapi.yml
- filename: axlehire-partner-information-api-openapi.yml
  format: yaml
  label: AxleHire (Jitsu) Partner Information API
  slug: axlehire-partner-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axlehire/openapi/axlehire-partner-information-api-openapi.yml
- filename: axlehire-shipping-information-api-openapi.yml
  format: yaml
  label: AxleHire (Jitsu) Shipping Information API
  slug: axlehire-shipping-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axlehire/openapi/axlehire-shipping-information-api-openapi.yml
- filename: axlehire-tracking-information-api-openapi.yml
  format: yaml
  label: AxleHire (Jitsu) Tracking Information API
  slug: axlehire-tracking-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axlehire/openapi/axlehire-tracking-information-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: gojitsu.com
  mta_sts: false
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
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 10 08:49:50 2027 GMT
  host: gojitsu.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 08:00:38 2027 GMT
  host: docs.gojitsu.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 12:29:40 2027 GMT
  host: api.gojitsu.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AxleHire (Jitsu) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AxleHire (Jitsu), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: AxleHire (Jitsu)
provider_slug: axlehire
slug: axlehire-domain-security
source_filename: axlehire-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gojitsu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:49:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.gojitsu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 08:00:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.gojitsu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:29:40 2027 GMT\n  hsts: null\ndomains:\n- domain: gojitsu.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n\
  \  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/axlehire/security/axlehire-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Logistics
- Last Mile Delivery
- Shipping
- Parcel
- Transportation
- Supply Chain
- E-Commerce
- Tracking
- Webhook
---
