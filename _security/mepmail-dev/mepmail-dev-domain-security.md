---
api_specs:
- filename: mepmail-dev-account-api-openapi.yml
  format: yaml
  label: MepMail Account API
  slug: mepmail-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-account-api-openapi.yml
- filename: mepmail-dev-api-keys-api-openapi.yml
  format: yaml
  label: MepMail API keys API
  slug: mepmail-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-api-keys-api-openapi.yml
- filename: mepmail-dev-audiences-api-openapi.yml
  format: yaml
  label: MepMail Audiences API
  slug: mepmail-dev-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-audiences-api-openapi.yml
- filename: mepmail-dev-broadcasts-api-openapi.yml
  format: yaml
  label: MepMail Broadcasts API
  slug: mepmail-dev-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-broadcasts-api-openapi.yml
- filename: mepmail-dev-contact-properties-api-openapi.yml
  format: yaml
  label: MepMail Contact properties API
  slug: mepmail-dev-contact-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-contact-properties-api-openapi.yml
- filename: mepmail-dev-contacts-api-openapi.yml
  format: yaml
  label: MepMail Contacts API
  slug: mepmail-dev-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-contacts-api-openapi.yml
- filename: mepmail-dev-domains-api-openapi.yml
  format: yaml
  label: MepMail Domains API
  slug: mepmail-dev-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-domains-api-openapi.yml
- filename: mepmail-dev-emails-api-openapi.yml
  format: yaml
  label: MepMail Emails API
  slug: mepmail-dev-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-emails-api-openapi.yml
- filename: mepmail-dev-segments-api-openapi.yml
  format: yaml
  label: MepMail Segments API
  slug: mepmail-dev-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-segments-api-openapi.yml
- filename: mepmail-dev-suppressions-api-openapi.yml
  format: yaml
  label: MepMail Suppressions API
  slug: mepmail-dev-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-suppressions-api-openapi.yml
- filename: mepmail-dev-templates-api-openapi.yml
  format: yaml
  label: MepMail Templates API
  slug: mepmail-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-templates-api-openapi.yml
- filename: mepmail-dev-topics-api-openapi.yml
  format: yaml
  label: MepMail Topics API
  slug: mepmail-dev-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-topics-api-openapi.yml
- filename: mepmail-dev-webhooks-api-openapi.yml
  format: yaml
  label: MepMail Webhooks API
  slug: mepmail-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mepmail-dev/openapi/mepmail-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mepmail.dev
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  8 15:09:49 2027 GMT
  host: mepmail.dev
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
- cert_expires: Feb 26 16:13:18 2027 GMT
  host: docs.mepmail.dev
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
- cert_expires: Feb 26 16:13:18 2027 GMT
  host: api.mepmail.dev
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MepMail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MepMail, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: MepMail
provider_slug: mepmail-dev
slug: mepmail-dev-domain-security
source_filename: mepmail-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mepmail.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 15:09:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.mepmail.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:13:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mepmail.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:13:18 2027 GMT\n  hsts: null\ndomains:\n- domain: mepmail.dev\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mepmail-dev/security/mepmail-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email
- Services
- Communications
- Developers
---
