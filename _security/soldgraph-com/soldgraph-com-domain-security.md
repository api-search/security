---
api_specs:
- filename: soldgraph-com-account-api-openapi.yml
  format: yaml
  label: soldgraph-com Account API
  slug: soldgraph-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldgraph-com/openapi/soldgraph-com-account-api-openapi.yml
- filename: soldgraph-com-batches-api-openapi.yml
  format: yaml
  label: soldgraph-com Batches API
  slug: soldgraph-com-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldgraph-com/openapi/soldgraph-com-batches-api-openapi.yml
- filename: soldgraph-com-depop-api-openapi.yml
  format: yaml
  label: soldgraph-com Depop API
  slug: soldgraph-com-depop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldgraph-com/openapi/soldgraph-com-depop-api-openapi.yml
- filename: soldgraph-com-ebay-api-openapi.yml
  format: yaml
  label: soldgraph-com eBay API
  slug: soldgraph-com-ebay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldgraph-com/openapi/soldgraph-com-ebay-api-openapi.yml
- filename: soldgraph-com-facebook-marketplace-api-openapi.yml
  format: yaml
  label: soldgraph-com Facebook Marketplace API
  slug: soldgraph-com-facebook-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldgraph-com/openapi/soldgraph-com-facebook-marketplace-api-openapi.yml
- filename: soldgraph-com-jobs-api-openapi.yml
  format: yaml
  label: soldgraph-com Jobs API
  slug: soldgraph-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldgraph-com/openapi/soldgraph-com-jobs-api-openapi.yml
- filename: soldgraph-com-mercari-api-openapi.yml
  format: yaml
  label: soldgraph-com Mercari API
  slug: soldgraph-com-mercari-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldgraph-com/openapi/soldgraph-com-mercari-api-openapi.yml
- filename: soldgraph-com-offerup-api-openapi.yml
  format: yaml
  label: soldgraph-com Offer Up API
  slug: soldgraph-com-offerup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldgraph-com/openapi/soldgraph-com-offerup-api-openapi.yml
- filename: soldgraph-com-poshmark-api-openapi.yml
  format: yaml
  label: soldgraph-com Poshmark API
  slug: soldgraph-com-poshmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldgraph-com/openapi/soldgraph-com-poshmark-api-openapi.yml
- filename: soldgraph-com-tcgplayer-api-openapi.yml
  format: yaml
  label: soldgraph-com TC Gplayer API
  slug: soldgraph-com-tcgplayer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldgraph-com/openapi/soldgraph-com-tcgplayer-api-openapi.yml
- filename: soldgraph-com-vinted-api-openapi.yml
  format: yaml
  label: soldgraph-com Vinted API
  slug: soldgraph-com-vinted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldgraph-com/openapi/soldgraph-com-vinted-api-openapi.yml
- filename: soldgraph-com-whatnot-api-openapi.yml
  format: yaml
  label: soldgraph-com Whatnot API
  slug: soldgraph-com-whatnot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldgraph-com/openapi/soldgraph-com-whatnot-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: soldgraph.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 03:17:47 2027 GMT
  host: soldgraph.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 15:21:05 2027 GMT
  host: api.soldgraph.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: soldgraph-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for soldgraph-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: soldgraph-com
provider_slug: soldgraph-com
slug: soldgraph-com-domain-security
source_filename: soldgraph-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soldgraph.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 03:17:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.soldgraph.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 15:21:05 2027 GMT\n  hsts: null\ndomains:\n- domain: soldgraph.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soldgraph-com/security/soldgraph-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Resale
- Marketplace
- Pricing
- Data
---
