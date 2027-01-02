---
api_specs:
- filename: generect-com-1-auth-api-openapi.yml
  format: yaml
  label: Generect 1. Auth API
  slug: generect-com-1-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-1-auth-api-openapi.yml
- filename: generect-com-10-phone-api-openapi.yml
  format: yaml
  label: Generect 10. Phone API
  slug: generect-com-10-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-10-phone-api-openapi.yml
- filename: generect-com-11-webhooks-api-openapi.yml
  format: yaml
  label: Generect 11. Webhooks API
  slug: generect-com-11-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-11-webhooks-api-openapi.yml
- filename: generect-com-2-transactions-api-openapi.yml
  format: yaml
  label: Generect 2. Transactions API
  slug: generect-com-2-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-2-transactions-api-openapi.yml
- filename: generect-com-3-leads-api-openapi.yml
  format: yaml
  label: Generect 3. Leads API
  slug: generect-com-3-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-3-leads-api-openapi.yml
- filename: generect-com-4-companies-api-openapi.yml
  format: yaml
  label: Generect 4. Companies API
  slug: generect-com-4-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-4-companies-api-openapi.yml
- filename: generect-com-5-preview-api-openapi.yml
  format: yaml
  label: Generect 5. Preview API
  slug: generect-com-5-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-5-preview-api-openapi.yml
- filename: generect-com-6-enrich-api-openapi.yml
  format: yaml
  label: Generect 6. Enrich API
  slug: generect-com-6-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-6-enrich-api-openapi.yml
- filename: generect-com-7-email-api-openapi.yml
  format: yaml
  label: Generect 7. Email API
  slug: generect-com-7-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-7-email-api-openapi.yml
- filename: generect-com-8-accounts-api-openapi.yml
  format: yaml
  label: Generect 8. Accounts API
  slug: generect-com-8-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-8-accounts-api-openapi.yml
- filename: generect-com-9-search-api-openapi.yml
  format: yaml
  label: Generect 9. Search API
  slug: generect-com-9-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-9-search-api-openapi.yml
- filename: generect-com-auth-api-openapi.yml
  format: yaml
  label: Generect Auth API
  slug: generect-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-auth-api-openapi.yml
- filename: generect-com-linked-in-api-openapi.yml
  format: yaml
  label: Generect Linked In API
  slug: generect-com-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generect-com/openapi/generect-com-linked-in-api-openapi.yml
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
  domain: generect.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 12 22:49:47 2027 GMT
  host: generect.com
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
- cert_expires: Mar 10 01:15:52 2027 GMT
  host: docs.generect.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 05:28:58 2027 GMT
  host: api.generect.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Generect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Generect, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Generect
provider_slug: generect-com
slug: generect-com-domain-security
source_filename: generect-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: generect.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:49:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.generect.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:15:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.generect.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 05:28:58 2027 GMT\n  hsts: null\ndomains:\n- domain: generect.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/generect-com/security/generect-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- Lead Generation
- Real-Time Data
- Software-as-a-Service
---
