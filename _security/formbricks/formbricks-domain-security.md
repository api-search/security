---
api_specs:
- filename: formbricks-action-classes-api-openapi.yml
  format: yaml
  label: Formbricks Action Classes API
  slug: formbricks-action-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formbricks/openapi/formbricks-action-classes-api-openapi.yml
- filename: formbricks-client-api-openapi.yml
  format: yaml
  label: Formbricks Client API
  slug: formbricks-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formbricks/openapi/formbricks-client-api-openapi.yml
- filename: formbricks-contacts-api-openapi.yml
  format: yaml
  label: Formbricks Contacts API
  slug: formbricks-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formbricks/openapi/formbricks-contacts-api-openapi.yml
- filename: formbricks-me-api-openapi.yml
  format: yaml
  label: Formbricks Me API
  slug: formbricks-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formbricks/openapi/formbricks-me-api-openapi.yml
- filename: formbricks-responses-api-openapi.yml
  format: yaml
  label: Formbricks Responses API
  slug: formbricks-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formbricks/openapi/formbricks-responses-api-openapi.yml
- filename: formbricks-surveys-api-openapi.yml
  format: yaml
  label: Formbricks Surveys API
  slug: formbricks-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formbricks/openapi/formbricks-surveys-api-openapi.yml
- filename: formbricks-webhooks-api-openapi.yml
  format: yaml
  label: Formbricks Webhooks API
  slug: formbricks-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formbricks/openapi/formbricks-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@formbricks.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: formbricks.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 12 15:51:50 2027 GMT
  host: www.formbricks.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 12 15:51:50 2027 GMT
  host: formbricks.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 12 15:51:50 2027 GMT
  host: app.formbricks.com
  hsts: true
  hsts_max_age: 63072000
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
name: Formbricks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Formbricks, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Formbricks
provider_slug: formbricks
slug: formbricks-domain-security
source_filename: formbricks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.formbricks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:51:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: formbricks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:51:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.formbricks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:51:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: formbricks.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0\
  \ iodef \"mailto:security@formbricks.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/formbricks/security/formbricks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Surveys
- Experience Management
- Feedback
- Forms
- Open Source
---
