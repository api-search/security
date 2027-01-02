---
api_specs:
- filename: distyra-authentication-api-openapi.yml
  format: yaml
  label: Distyra Authentication API
  slug: distyra-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-authentication-api-openapi.yml
- filename: distyra-billing-api-openapi.yml
  format: yaml
  label: Distyra Billing API
  slug: distyra-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-billing-api-openapi.yml
- filename: distyra-catalog-api-openapi.yml
  format: yaml
  label: Distyra Catalog API
  slug: distyra-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-catalog-api-openapi.yml
- filename: distyra-connect-api-openapi.yml
  format: yaml
  label: Distyra Connect API
  slug: distyra-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-connect-api-openapi.yml
- filename: distyra-enrichment-api-openapi.yml
  format: yaml
  label: Distyra Enrichment API
  slug: distyra-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-enrichment-api-openapi.yml
- filename: distyra-feedback-api-openapi.yml
  format: yaml
  label: Distyra Feedback API
  slug: distyra-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-feedback-api-openapi.yml
- filename: distyra-system-api-openapi.yml
  format: yaml
  label: Distyra System API
  slug: distyra-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-system-api-openapi.yml
- filename: distyra-underwriting-api-openapi.yml
  format: yaml
  label: Distyra Underwriting API
  slug: distyra-underwriting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-underwriting-api-openapi.yml
- filename: distyra-webhooks-api-openapi.yml
  format: yaml
  label: Distyra Webhooks API
  slug: distyra-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/distyra/openapi/distyra-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@distyra.eu"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: distyra.eu
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 iodef "mailto:security@distyra.eu"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: distyra.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 19:08:01 2027 GMT
  host: distyra.eu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 09:17:11 2027 GMT
  host: www.distyra.eu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 08:07:39 2027 GMT
  host: api.distyra.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Distyra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Distyra, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Distyra
provider_slug: distyra
slug: distyra-domain-security
source_filename: distyra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: distyra.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:08:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.distyra.eu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 09:17:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.distyra.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:07:39 2027 GMT\n  hsts: null\ndomains:\n- domain: distyra.eu\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@distyra.eu\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n- domain: distyra.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:security@distyra.eu\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/distyra/security/distyra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Banking
- Fintech
- European
- Open Banking
- PSD2
- Transaction Enrichment
---
