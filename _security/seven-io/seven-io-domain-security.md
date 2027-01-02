---
api_specs:
- filename: seven-io-events-api-openapi.yml
  format: yaml
  label: seven.io Events API
  slug: seven-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-io/openapi/seven-io-events-api-openapi.yml
- filename: seven-io-journal-api-openapi.yml
  format: yaml
  label: seven.io Journal API
  slug: seven-io-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-io/openapi/seven-io-journal-api-openapi.yml
- filename: seven-io-lookup-api-openapi.yml
  format: yaml
  label: seven.io Lookup API
  slug: seven-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-io/openapi/seven-io-lookup-api-openapi.yml
- filename: seven-io-messages-api-openapi.yml
  format: yaml
  label: seven.io Messages API
  slug: seven-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-io/openapi/seven-io-messages-api-openapi.yml
- filename: seven-io-numbers-api-openapi.yml
  format: yaml
  label: seven.io Numbers API
  slug: seven-io-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-io/openapi/seven-io-numbers-api-openapi.yml
- filename: seven-io-rcs-api-openapi.yml
  format: yaml
  label: seven.io Rcs API
  slug: seven-io-rcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-io/openapi/seven-io-rcs-api-openapi.yml
- filename: seven-io-revoke-api-openapi.yml
  format: yaml
  label: seven.io Revoke API
  slug: seven-io-revoke-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-io/openapi/seven-io-revoke-api-openapi.yml
- filename: seven-io-seven-io-api-api-openapi.yml
  format: yaml
  label: seven.io Seven.io API
  slug: seven-io-seven-io-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-io/openapi/seven-io-seven-io-api-api-openapi.yml
- filename: seven-io-token-api-openapi.yml
  format: yaml
  label: seven.io Token API
  slug: seven-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-io/openapi/seven-io-token-api-openapi.yml
- filename: seven-io-voice-api-openapi.yml
  format: yaml
  label: seven.io Voice API
  slug: seven-io-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-io/openapi/seven-io-voice-api-openapi.yml
- filename: seven-io-waba-api-openapi.yml
  format: yaml
  label: seven.io Waba API
  slug: seven-io-waba-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-io/openapi/seven-io-waba-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 iodef "mailto:webmaster@seven.io"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: seven.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Jan 19 15:55:34 2027 GMT
  host: www.seven.io
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 03:12:04 2027 GMT
  host: docs.seven.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 20:00:13 2027 GMT
  host: gateway.seven.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: seven.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for seven.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: seven.io
provider_slug: seven-io
slug: seven-io-domain-security
source_filename: seven-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.seven.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:55:34 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: docs.seven.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:12:04 2027 GMT\n  hsts: false\n- host: gateway.seven.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 20:00:13 2027 GMT\n  hsts: false\ndomains:\n- domain: seven.io\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:webmaster@seven.io\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seven-io/security/seven-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SMS
- Voice
- Messaging
- CPaaS
- Germany
---
