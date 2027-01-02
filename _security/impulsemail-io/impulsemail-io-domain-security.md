---
api_specs:
- filename: impulsemail-io-credentials-team-api-openapi.yml
  format: yaml
  label: ImpulseMail Credentials & Team API
  slug: impulsemail-io-credentials-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-credentials-team-api-openapi.yml
- filename: impulsemail-io-deliverability-api-openapi.yml
  format: yaml
  label: ImpulseMail Deliverability API
  slug: impulsemail-io-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-deliverability-api-openapi.yml
- filename: impulsemail-io-deliverability-dmarc-api-openapi.yml
  format: yaml
  label: ImpulseMail Deliverability & DMARC API
  slug: impulsemail-io-deliverability-dmarc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-deliverability-dmarc-api-openapi.yml
- filename: impulsemail-io-domains-api-openapi.yml
  format: yaml
  label: ImpulseMail Domains API
  slug: impulsemail-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-domains-api-openapi.yml
- filename: impulsemail-io-events-suppressions-api-openapi.yml
  format: yaml
  label: ImpulseMail Events & Suppressions API
  slug: impulsemail-io-events-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-events-suppressions-api-openapi.yml
- filename: impulsemail-io-inbound-api-openapi.yml
  format: yaml
  label: ImpulseMail Inbound API
  slug: impulsemail-io-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-inbound-api-openapi.yml
- filename: impulsemail-io-messages-scheduling-api-openapi.yml
  format: yaml
  label: ImpulseMail Messages & Scheduling API
  slug: impulsemail-io-messages-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-messages-scheduling-api-openapi.yml
- filename: impulsemail-io-reports-testing-api-openapi.yml
  format: yaml
  label: ImpulseMail Reports & Testing API
  slug: impulsemail-io-reports-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-reports-testing-api-openapi.yml
- filename: impulsemail-io-send-api-openapi.yml
  format: yaml
  label: ImpulseMail Send API
  slug: impulsemail-io-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-send-api-openapi.yml
- filename: impulsemail-io-templates-api-openapi.yml
  format: yaml
  label: ImpulseMail Templates API
  slug: impulsemail-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-templates-api-openapi.yml
- filename: impulsemail-io-webhooks-api-openapi.yml
  format: yaml
  label: ImpulseMail Webhooks API
  slug: impulsemail-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsemail-io/openapi/impulsemail-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:postmaster@impulsemail.io"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: impulsemail.io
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
- cert_expires: Feb 21 04:42:41 2027 GMT
  host: impulsemail.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ImpulseMail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ImpulseMail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ImpulseMail
provider_slug: impulsemail-io
slug: impulsemail-io-domain-security
source_filename: impulsemail-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: impulsemail.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 04:42:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: impulsemail.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:postmaster@impulsemail.io\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/impulsemail-io/security/impulsemail-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Email
- Transactional Email
- SMTP
- Email Deliverability
- DMARC
- Webhook
- MCP
---
