---
api_specs:
- filename: screenrove-com-checks-api-openapi.yml
  format: yaml
  label: Screenrove Checks API
  slug: screenrove-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-checks-api-openapi.yml
- filename: screenrove-com-comparisons-api-openapi.yml
  format: yaml
  label: Screenrove Comparisons API
  slug: screenrove-com-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-comparisons-api-openapi.yml
- filename: screenrove-com-emails-api-openapi.yml
  format: yaml
  label: Screenrove Emails API
  slug: screenrove-com-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-emails-api-openapi.yml
- filename: screenrove-com-flows-api-openapi.yml
  format: yaml
  label: Screenrove Flows API
  slug: screenrove-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-flows-api-openapi.yml
- filename: screenrove-com-handoffs-api-openapi.yml
  format: yaml
  label: Screenrove Handoffs API
  slug: screenrove-com-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-handoffs-api-openapi.yml
- filename: screenrove-com-logos-api-openapi.yml
  format: yaml
  label: Screenrove Logos API
  slug: screenrove-com-logos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-logos-api-openapi.yml
- filename: screenrove-com-motion-api-openapi.yml
  format: yaml
  label: Screenrove Motion API
  slug: screenrove-com-motion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-motion-api-openapi.yml
- filename: screenrove-com-names-api-openapi.yml
  format: yaml
  label: Screenrove Names API
  slug: screenrove-com-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-names-api-openapi.yml
- filename: screenrove-com-picks-api-openapi.yml
  format: yaml
  label: Screenrove Picks API
  slug: screenrove-com-picks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-picks-api-openapi.yml
- filename: screenrove-com-products-api-openapi.yml
  format: yaml
  label: Screenrove Products API
  slug: screenrove-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-products-api-openapi.yml
- filename: screenrove-com-recipes-api-openapi.yml
  format: yaml
  label: Screenrove Recipes API
  slug: screenrove-com-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-recipes-api-openapi.yml
- filename: screenrove-com-screens-api-openapi.yml
  format: yaml
  label: Screenrove Screens API
  slug: screenrove-com-screens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-screens-api-openapi.yml
- filename: screenrove-com-tags-api-openapi.yml
  format: yaml
  label: Screenrove Tags API
  slug: screenrove-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-tags-api-openapi.yml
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
  domain: screenrove.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 21:18:54 2027 GMT
  host: screenrove.com
  hsts: false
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
name: Screenrove Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Screenrove, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Screenrove
provider_slug: screenrove-com
slug: screenrove-com-domain-security
source_filename: screenrove-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: screenrove.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 21:18:54 2027 GMT\n  hsts: false\ndomains:\n- domain: screenrove.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/screenrove-com/security/screenrove-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Design
- UI
- Screens
---
