---
api_specs:
- filename: localize-io-assets-api-openapi.yml
  format: yaml
  label: Localize.io Assets API
  slug: localize-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localize-io/openapi/localize-io-assets-api-openapi.yml
- filename: localize-io-configuration-api-openapi.yml
  format: yaml
  label: Localize.io Configuration API
  slug: localize-io-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localize-io/openapi/localize-io-configuration-api-openapi.yml
- filename: localize-io-costs-api-openapi.yml
  format: yaml
  label: Localize.io Costs API
  slug: localize-io-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localize-io/openapi/localize-io-costs-api-openapi.yml
- filename: localize-io-feedback-api-openapi.yml
  format: yaml
  label: Localize.io Feedback API
  slug: localize-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localize-io/openapi/localize-io-feedback-api-openapi.yml
- filename: localize-io-jobs-api-openapi.yml
  format: yaml
  label: Localize.io Jobs API
  slug: localize-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localize-io/openapi/localize-io-jobs-api-openapi.yml
- filename: localize-io-linguists-api-openapi.yml
  format: yaml
  label: Localize.io Linguists API
  slug: localize-io-linguists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localize-io/openapi/localize-io-linguists-api-openapi.yml
- filename: localize-io-ops-api-openapi.yml
  format: yaml
  label: Localize.io Ops API
  slug: localize-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localize-io/openapi/localize-io-ops-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: localize.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 01:30:06 2027 GMT
  host: localize.io
  hsts: false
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
- cert_expires: Mar  3 06:53:50 2027 GMT
  host: t.localize.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Localize.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Localize.io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Localize.io
provider_slug: localize-io
slug: localize-io-domain-security
source_filename: localize-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: localize.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:30:06 2027 GMT\n  hsts: false\n- host: t.localize.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 06:53:50 2027 GMT\n  hsts: null\ndomains:\n- domain: localize.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/localize-io/security/localize-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Localization
- Translation API
- Human Review
- Translation Memory
- AI Translation
---
