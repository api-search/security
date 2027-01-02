---
api_specs:
- filename: borglayer-com-balance-api-openapi.yml
  format: yaml
  label: BorgLayer Balance API
  slug: borglayer-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/borglayer-com/openapi/borglayer-com-balance-api-openapi.yml
- filename: borglayer-com-chains-api-openapi.yml
  format: yaml
  label: BorgLayer Chains API
  slug: borglayer-com-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/borglayer-com/openapi/borglayer-com-chains-api-openapi.yml
- filename: borglayer-com-domains-api-openapi.yml
  format: yaml
  label: BorgLayer Domains API
  slug: borglayer-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/borglayer-com/openapi/borglayer-com-domains-api-openapi.yml
- filename: borglayer-com-formation-api-openapi.yml
  format: yaml
  label: BorgLayer Formation API
  slug: borglayer-com-formation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/borglayer-com/openapi/borglayer-com-formation-api-openapi.yml
- filename: borglayer-com-marketplace-api-openapi.yml
  format: yaml
  label: BorgLayer Marketplace API
  slug: borglayer-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/borglayer-com/openapi/borglayer-com-marketplace-api-openapi.yml
- filename: borglayer-com-register-api-openapi.yml
  format: yaml
  label: BorgLayer Register API
  slug: borglayer-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/borglayer-com/openapi/borglayer-com-register-api-openapi.yml
- filename: borglayer-com-registrant-profiles-api-openapi.yml
  format: yaml
  label: BorgLayer Registrant Profiles API
  slug: borglayer-com-registrant-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/borglayer-com/openapi/borglayer-com-registrant-profiles-api-openapi.yml
- filename: borglayer-com-search-api-openapi.yml
  format: yaml
  label: BorgLayer Search API
  slug: borglayer-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/borglayer-com/openapi/borglayer-com-search-api-openapi.yml
- filename: borglayer-com-transfer-in-api-openapi.yml
  format: yaml
  label: BorgLayer Transfer In API
  slug: borglayer-com-transfer-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/borglayer-com/openapi/borglayer-com-transfer-in-api-openapi.yml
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
  domain: borglayer.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 06:54:11 2027 GMT
  host: borglayer.com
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
- cert_expires: Feb 23 06:54:11 2027 GMT
  host: api.borglayer.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BorgLayer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BorgLayer, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BorgLayer
provider_slug: borglayer-com
slug: borglayer-com-domain-security
source_filename: borglayer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: borglayer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:54:11 2027 GMT\n  hsts: false\n- host: api.borglayer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:54:11 2027 GMT\n  hsts: false\ndomains:\n- domain: borglayer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/borglayer-com/security/borglayer-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Wallets
- Domains
- Hosting
- Email
---
