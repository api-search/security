---
api_specs:
- filename: vantiv-authorizations-api-openapi.yml
  format: yaml
  label: Vantiv Authorizations API
  slug: vantiv-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantiv/openapi/vantiv-authorizations-api-openapi.yml
- filename: vantiv-captures-api-openapi.yml
  format: yaml
  label: Vantiv Captures API
  slug: vantiv-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantiv/openapi/vantiv-captures-api-openapi.yml
- filename: vantiv-chargebacks-api-openapi.yml
  format: yaml
  label: Vantiv Chargebacks API
  slug: vantiv-chargebacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantiv/openapi/vantiv-chargebacks-api-openapi.yml
- filename: vantiv-credits-api-openapi.yml
  format: yaml
  label: Vantiv Credits API
  slug: vantiv-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantiv/openapi/vantiv-credits-api-openapi.yml
- filename: vantiv-documents-api-openapi.yml
  format: yaml
  label: Vantiv Documents API
  slug: vantiv-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantiv/openapi/vantiv-documents-api-openapi.yml
- filename: vantiv-echeck-api-openapi.yml
  format: yaml
  label: Vantiv eCheck API
  slug: vantiv-echeck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantiv/openapi/vantiv-echeck-api-openapi.yml
- filename: vantiv-recurring-api-openapi.yml
  format: yaml
  label: Vantiv Recurring API
  slug: vantiv-recurring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantiv/openapi/vantiv-recurring-api-openapi.yml
- filename: vantiv-sales-api-openapi.yml
  format: yaml
  label: Vantiv Sales API
  slug: vantiv-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantiv/openapi/vantiv-sales-api-openapi.yml
- filename: vantiv-tokenization-api-openapi.yml
  format: yaml
  label: Vantiv Tokenization API
  slug: vantiv-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantiv/openapi/vantiv-tokenization-api-openapi.yml
- filename: vantiv-voids-api-openapi.yml
  format: yaml
  label: Vantiv Voids API
  slug: vantiv-voids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantiv/openapi/vantiv-voids-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vantiv.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vantivprelive.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: developer.vantiv.com
  https: false
  https_record:
    present: false
- host: www.vantiv.com
  https: false
  https_record:
    present: false
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: payments.vantivprelive.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vantiv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vantiv, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vantiv
provider_slug: vantiv
slug: vantiv-domain-security
source_filename: vantiv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.vantiv.com\n  https_record:\n    present: false\n  https: false\n- host: www.vantiv.com\n  https_record:\n    present: false\n  https: false\n- host: payments.vantivprelive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: vantiv.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vantivprelive.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vantiv/security/vantiv-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Payment Processing
- E-Commerce
- Finance
- Fintech
- Fortune 1000
---
