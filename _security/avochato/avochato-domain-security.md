---
api_specs:
- filename: avochato-avochato-api-api-openapi.yml
  format: yaml
  label: Avochato Avochato API
  slug: avochato-avochato-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-avochato-api-api-openapi.yml
- filename: avochato-broadcasts-api-openapi.yml
  format: yaml
  label: Avochato Broadcasts API
  slug: avochato-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-broadcasts-api-openapi.yml
- filename: avochato-campaigns-api-openapi.yml
  format: yaml
  label: Avochato Campaigns API
  slug: avochato-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-campaigns-api-openapi.yml
- filename: avochato-contacts-api-openapi.yml
  format: yaml
  label: Avochato Contacts API
  slug: avochato-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-contacts-api-openapi.yml
- filename: avochato-links-api-openapi.yml
  format: yaml
  label: Avochato Links API
  slug: avochato-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-links-api-openapi.yml
- filename: avochato-messages-api-openapi.yml
  format: yaml
  label: Avochato Messages API
  slug: avochato-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-messages-api-openapi.yml
- filename: avochato-tickets-api-openapi.yml
  format: yaml
  label: Avochato Tickets API
  slug: avochato-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avochato/openapi/avochato-tickets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issuewild "amazonaws.com"
  - 0 iodef "mailto:ops@avochato.com"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: avochato.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: www.avochato.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Avochato Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Avochato, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Avochato
provider_slug: avochato
slug: avochato-domain-security
source_filename: avochato-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.avochato.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: avochato.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 iodef \"mailto:ops@avochato.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avochato/security/avochato-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Messaging
- SMS
- RCS
- Voice
- Business
---
