---
api_specs:
- filename: clerk-io-accessories-api-openapi.yml
  format: yaml
  label: Clerk.io Accessories API
  slug: clerk-io-accessories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-accessories-api-openapi.yml
- filename: clerk-io-audiences-api-openapi.yml
  format: yaml
  label: Clerk.io Audiences API
  slug: clerk-io-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-audiences-api-openapi.yml
- filename: clerk-io-campaigns-api-openapi.yml
  format: yaml
  label: Clerk.io Campaigns API
  slug: clerk-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-campaigns-api-openapi.yml
- filename: clerk-io-merchandising-api-openapi.yml
  format: yaml
  label: Clerk.io Merchandising API
  slug: clerk-io-merchandising-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-merchandising-api-openapi.yml
- filename: clerk-io-privacy-api-openapi.yml
  format: yaml
  label: Clerk.io Privacy API
  slug: clerk-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-privacy-api-openapi.yml
- filename: clerk-io-recommendations-api-openapi.yml
  format: yaml
  label: Clerk.io Recommendations API
  slug: clerk-io-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-recommendations-api-openapi.yml
- filename: clerk-io-search-api-openapi.yml
  format: yaml
  label: Clerk.io Search API
  slug: clerk-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-search-api-openapi.yml
- filename: clerk-io-categories-api-openapi.yml
  format: yaml
  label: Clerk.io Categories API
  slug: clerk-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-categories-api-openapi.yml
- filename: clerk-io-customers-api-openapi.yml
  format: yaml
  label: Clerk.io Customers API
  slug: clerk-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-customers-api-openapi.yml
- filename: clerk-io-customized-search-api-openapi.yml
  format: yaml
  label: Clerk.io Customized Search API
  slug: clerk-io-customized-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-customized-search-api-openapi.yml
- filename: clerk-io-log-api-openapi.yml
  format: yaml
  label: Clerk.io Log API
  slug: clerk-io-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-log-api-openapi.yml
- filename: clerk-io-orders-api-openapi.yml
  format: yaml
  label: Clerk.io Orders API
  slug: clerk-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-orders-api-openapi.yml
- filename: clerk-io-pages-api-openapi.yml
  format: yaml
  label: Clerk.io Pages API
  slug: clerk-io-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-pages-api-openapi.yml
- filename: clerk-io-product-api-openapi.yml
  format: yaml
  label: Clerk.io Product API
  slug: clerk-io-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-product-api-openapi.yml
- filename: clerk-io-products-api-openapi.yml
  format: yaml
  label: Clerk.io Products API
  slug: clerk-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-products-api-openapi.yml
- filename: clerk-io-redirects-api-openapi.yml
  format: yaml
  label: Clerk.io Redirects API
  slug: clerk-io-redirects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-redirects-api-openapi.yml
- filename: clerk-io-subscriber-api-openapi.yml
  format: yaml
  label: Clerk.io Subscriber API
  slug: clerk-io-subscriber-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-subscriber-api-openapi.yml
- filename: clerk-io-synonyms-api-openapi.yml
  format: yaml
  label: Clerk.io Synonyms API
  slug: clerk-io-synonyms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-synonyms-api-openapi.yml
- filename: clerk-io-token-api-openapi.yml
  format: yaml
  label: Clerk.io Token API
  slug: clerk-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerk-io/openapi/clerk-io-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:product-devops@clerk.io"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clerk.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 18 12:49:43 2027 GMT
  host: www.clerk.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 19:28:39 2027 GMT
  host: docs.clerk.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: api.clerk.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Clerk.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clerk.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Clerk.io
provider_slug: clerk-io
slug: clerk-io-domain-security
source_filename: clerk-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clerk.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 12:49:43 2027 GMT\n  hsts: false\n- host: docs.clerk.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:28:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.clerk.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: clerk.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:product-devops@clerk.io\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue\
  \ \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clerk-io/security/clerk-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Commerce
- E-Commerce
- Email Marketing
- Personalization
- Recommendations
- Search
---
