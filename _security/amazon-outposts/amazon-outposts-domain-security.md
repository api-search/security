---
api_specs:
- filename: amazon-outposts-catalog-api-openapi.yml
  format: yaml
  label: Amazon Outposts Catalog API
  slug: amazon-outposts-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-catalog-api-openapi.yml
- filename: amazon-outposts-connections-api-openapi.yml
  format: yaml
  label: Amazon Outposts Connections API
  slug: amazon-outposts-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-connections-api-openapi.yml
- filename: amazon-outposts-list-orders-api-openapi.yml
  format: yaml
  label: Amazon Outposts List Orders API
  slug: amazon-outposts-list-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-list-orders-api-openapi.yml
- filename: amazon-outposts-orders-api-openapi.yml
  format: yaml
  label: Amazon Outposts Orders API
  slug: amazon-outposts-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-orders-api-openapi.yml
- filename: amazon-outposts-outposts-api-openapi.yml
  format: yaml
  label: Amazon Outposts API
  slug: amazon-outposts-outposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-outposts-api-openapi.yml
- filename: amazon-outposts-sites-api-openapi.yml
  format: yaml
  label: Amazon Outposts Sites API
  slug: amazon-outposts-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-sites-api-openapi.yml
- filename: amazon-outposts-tags-api-openapi.yml
  format: yaml
  label: Amazon Outposts Tags API
  slug: amazon-outposts-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-tags-api-openapi.yml
- filename: amazon-outposts-capacity-api-openapi.yml
  format: yaml
  label: Amazon Outposts Outposts Capacity API
  slug: amazon-outposts-capacity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-capacity-api-openapi.yml
- filename: amazon-outposts-operations-api-openapi.yml
  format: yaml
  label: Amazon Outposts Outposts Operations API
  slug: amazon-outposts-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-operations-api-openapi.yml
- filename: amazon-outposts-quotes-api-openapi.yml
  format: yaml
  label: Amazon Outposts Outposts Quotes API
  slug: amazon-outposts-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-quotes-api-openapi.yml
- filename: amazon-outposts-s3outposts-api-openapi.yml
  format: yaml
  label: Amazon Outposts Outposts S3Outposts API
  slug: amazon-outposts-s3outposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-s3outposts-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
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
name: Amazon Outposts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Outposts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Outposts
provider_slug: amazon-outposts
slug: amazon-outposts-domain-security
source_filename: amazon-outposts-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-outposts/security/amazon-outposts-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Edge Computing
- Hybrid Cloud
- Infrastructure
- On-Premises
---
