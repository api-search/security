---
api_specs:
- filename: sendora-se-broadcasts-api-openapi.yml
  format: yaml
  label: Sendora Broadcasts API
  slug: sendora-se-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-broadcasts-api-openapi.yml
- filename: sendora-se-domains-api-openapi.yml
  format: yaml
  label: Sendora Domains API
  slug: sendora-se-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-domains-api-openapi.yml
- filename: sendora-se-erasures-api-openapi.yml
  format: yaml
  label: Sendora Erasures API
  slug: sendora-se-erasures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-erasures-api-openapi.yml
- filename: sendora-se-inbound-api-openapi.yml
  format: yaml
  label: Sendora Inbound API
  slug: sendora-se-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-inbound-api-openapi.yml
- filename: sendora-se-keys-api-openapi.yml
  format: yaml
  label: Sendora Keys API
  slug: sendora-se-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-keys-api-openapi.yml
- filename: sendora-se-message-events-api-openapi.yml
  format: yaml
  label: Sendora Message events API
  slug: sendora-se-message-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-message-events-api-openapi.yml
- filename: sendora-se-messages-api-openapi.yml
  format: yaml
  label: Sendora Messages API
  slug: sendora-se-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-messages-api-openapi.yml
- filename: sendora-se-not-tracked-list-api-openapi.yml
  format: yaml
  label: Sendora Not-tracked list API
  slug: sendora-se-not-tracked-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-not-tracked-list-api-openapi.yml
- filename: sendora-se-received-mail-api-openapi.yml
  format: yaml
  label: Sendora Received mail API
  slug: sendora-se-received-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-received-mail-api-openapi.yml
- filename: sendora-se-sending-api-openapi.yml
  format: yaml
  label: Sendora Sending API
  slug: sendora-se-sending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-sending-api-openapi.yml
- filename: sendora-se-servers-api-openapi.yml
  format: yaml
  label: Sendora Servers API
  slug: sendora-se-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-servers-api-openapi.yml
- filename: sendora-se-streams-api-openapi.yml
  format: yaml
  label: Sendora Streams API
  slug: sendora-se-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-streams-api-openapi.yml
- filename: sendora-se-suppressions-api-openapi.yml
  format: yaml
  label: Sendora Suppressions API
  slug: sendora-se-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-suppressions-api-openapi.yml
- filename: sendora-se-the-monthly-cap-api-openapi.yml
  format: yaml
  label: Sendora The monthly cap API
  slug: sendora-se-the-monthly-cap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-the-monthly-cap-api-openapi.yml
- filename: sendora-se-tracking-domains-api-openapi.yml
  format: yaml
  label: Sendora Tracking domains API
  slug: sendora-se-tracking-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-tracking-domains-api-openapi.yml
- filename: sendora-se-webhooks-api-openapi.yml
  format: yaml
  label: Sendora Webhooks API
  slug: sendora-se-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: sendora.se
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 23:12:27 2027 GMT
  host: sendora.se
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 21:20:26 2027 GMT
  host: api.sendora.se
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sendora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sendora, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Sendora
provider_slug: sendora-se
slug: sendora-se-domain-security
source_filename: sendora-se-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendora.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:12:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sendora.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:20:26 2027 GMT\n  hsts: null\ndomains:\n- domain: sendora.se\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendora-se/security/sendora-se-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email
- Transactional
- Sweden
- Software-as-a-Service
---
