---
api_specs:
- filename: tembrica-com-account-api-openapi.yml
  format: yaml
  label: Tembrica Account API
  slug: tembrica-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-account-api-openapi.yml
- filename: tembrica-com-approvals-api-openapi.yml
  format: yaml
  label: Tembrica Approvals API
  slug: tembrica-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-approvals-api-openapi.yml
- filename: tembrica-com-billing-api-openapi.yml
  format: yaml
  label: Tembrica Billing API
  slug: tembrica-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-billing-api-openapi.yml
- filename: tembrica-com-discovery-api-openapi.yml
  format: yaml
  label: Tembrica Discovery API
  slug: tembrica-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-discovery-api-openapi.yml
- filename: tembrica-com-feedback-api-openapi.yml
  format: yaml
  label: Tembrica Feedback API
  slug: tembrica-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-feedback-api-openapi.yml
- filename: tembrica-com-files-api-openapi.yml
  format: yaml
  label: Tembrica Files API
  slug: tembrica-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-files-api-openapi.yml
- filename: tembrica-com-guide-api-openapi.yml
  format: yaml
  label: Tembrica Guide API
  slug: tembrica-com-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-guide-api-openapi.yml
- filename: tembrica-com-keys-api-openapi.yml
  format: yaml
  label: Tembrica Keys API
  slug: tembrica-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-keys-api-openapi.yml
- filename: tembrica-com-runs-api-openapi.yml
  format: yaml
  label: Tembrica Runs API
  slug: tembrica-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-runs-api-openapi.yml
- filename: tembrica-com-start-api-openapi.yml
  format: yaml
  label: Tembrica Start API
  slug: tembrica-com-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-start-api-openapi.yml
- filename: tembrica-com-tools-api-openapi.yml
  format: yaml
  label: Tembrica Tools API
  slug: tembrica-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-tools-api-openapi.yml
- filename: tembrica-com-webhooks-api-openapi.yml
  format: yaml
  label: Tembrica Webhooks API
  slug: tembrica-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-webhooks-api-openapi.yml
- filename: tembrica-com-your-account-api-openapi.yml
  format: yaml
  label: Tembrica Your account API
  slug: tembrica-com-your-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-your-account-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@tembrica.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tembrica.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 07:36:33 2027 GMT
  host: tembrica.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tembrica Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tembrica, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Tembrica
provider_slug: tembrica-com
slug: tembrica-com-domain-security
source_filename: tembrica-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tembrica.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 07:36:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tembrica.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@tembrica.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tembrica-com/security/tembrica-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Tools
- Audio
- Video
- Artificial Intelligence
---
