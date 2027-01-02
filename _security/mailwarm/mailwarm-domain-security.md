---
api_specs:
- filename: mailwarm-account-api-openapi.yml
  format: yaml
  label: Mailwarm Account API
  slug: mailwarm-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-account-api-openapi.yml
- filename: mailwarm-campaigns-api-openapi.yml
  format: yaml
  label: Mailwarm Campaigns API
  slug: mailwarm-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-campaigns-api-openapi.yml
- filename: mailwarm-connection-api-openapi.yml
  format: yaml
  label: Mailwarm Connection API
  slug: mailwarm-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-connection-api-openapi.yml
- filename: mailwarm-content-api-openapi.yml
  format: yaml
  label: Mailwarm Content API
  slug: mailwarm-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-content-api-openapi.yml
- filename: mailwarm-deliverability-api-openapi.yml
  format: yaml
  label: Mailwarm Deliverability API
  slug: mailwarm-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-deliverability-api-openapi.yml
- filename: mailwarm-inbox-providers-api-openapi.yml
  format: yaml
  label: Mailwarm Inbox providers API
  slug: mailwarm-inbox-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-inbox-providers-api-openapi.yml
- filename: mailwarm-meta-api-openapi.yml
  format: yaml
  label: Mailwarm Meta API
  slug: mailwarm-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-meta-api-openapi.yml
- filename: mailwarm-schedule-api-openapi.yml
  format: yaml
  label: Mailwarm Schedule API
  slug: mailwarm-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-schedule-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mailwarm.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: www.mailwarm.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mailwarm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mailwarm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mailwarm
provider_slug: mailwarm
slug: mailwarm-domain-security
source_filename: mailwarm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mailwarm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: mailwarm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailwarm/security/mailwarm-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Email
- Email Deliverability
- Email Warm-up
- Sender Reputation
- Spam Prevention
- Y Combinator
---
