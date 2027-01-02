---
api_specs:
- filename: eusend-dev-api-keys-api-openapi.yml
  format: yaml
  label: eusend-dev API keys API
  slug: eusend-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eusend-dev/openapi/eusend-dev-api-keys-api-openapi.yml
- filename: eusend-dev-audiences-api-openapi.yml
  format: yaml
  label: eusend-dev Audiences API
  slug: eusend-dev-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eusend-dev/openapi/eusend-dev-audiences-api-openapi.yml
- filename: eusend-dev-broadcasts-api-openapi.yml
  format: yaml
  label: eusend-dev Broadcasts API
  slug: eusend-dev-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eusend-dev/openapi/eusend-dev-broadcasts-api-openapi.yml
- filename: eusend-dev-contact-properties-api-openapi.yml
  format: yaml
  label: eusend-dev Contact properties API
  slug: eusend-dev-contact-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eusend-dev/openapi/eusend-dev-contact-properties-api-openapi.yml
- filename: eusend-dev-contacts-api-openapi.yml
  format: yaml
  label: eusend-dev Contacts API
  slug: eusend-dev-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eusend-dev/openapi/eusend-dev-contacts-api-openapi.yml
- filename: eusend-dev-domains-api-openapi.yml
  format: yaml
  label: eusend-dev Domains API
  slug: eusend-dev-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eusend-dev/openapi/eusend-dev-domains-api-openapi.yml
- filename: eusend-dev-emails-api-openapi.yml
  format: yaml
  label: eusend-dev Emails API
  slug: eusend-dev-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eusend-dev/openapi/eusend-dev-emails-api-openapi.yml
- filename: eusend-dev-suppressions-api-openapi.yml
  format: yaml
  label: eusend-dev Suppressions API
  slug: eusend-dev-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eusend-dev/openapi/eusend-dev-suppressions-api-openapi.yml
- filename: eusend-dev-system-api-openapi.yml
  format: yaml
  label: eusend-dev System API
  slug: eusend-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eusend-dev/openapi/eusend-dev-system-api-openapi.yml
- filename: eusend-dev-templates-api-openapi.yml
  format: yaml
  label: eusend-dev Templates API
  slug: eusend-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eusend-dev/openapi/eusend-dev-templates-api-openapi.yml
- filename: eusend-dev-topics-api-openapi.yml
  format: yaml
  label: eusend-dev Topics API
  slug: eusend-dev-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eusend-dev/openapi/eusend-dev-topics-api-openapi.yml
- filename: eusend-dev-webhooks-api-openapi.yml
  format: yaml
  label: eusend-dev Webhooks API
  slug: eusend-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eusend-dev/openapi/eusend-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: eusend.dev
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  5 12:47:43 2027 GMT
  host: eusend.dev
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
- cert_expires: Jan 30 16:19:37 2027 GMT
  host: api.eusend.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: eusend-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for eusend-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: eusend-dev
provider_slug: eusend-dev
slug: eusend-dev-domain-security
source_filename: eusend-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eusend.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 12:47:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.eusend.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:19:37 2027 GMT\n  hsts: null\ndomains:\n- domain: eusend.dev\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eusend-dev/security/eusend-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email
- Transactional
- Marketing
- EU
- GDPR
---
