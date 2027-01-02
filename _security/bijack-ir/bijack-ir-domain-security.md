---
api_specs:
- filename: bijack-ir-loadboard-api-openapi.yml
  format: yaml
  label: Bijack Loadboard API
  slug: bijack-ir-loadboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-loadboard-api-openapi.yml
- filename: bijack-ir-blacklist-api-openapi.yml
  format: yaml
  label: Bijack Blacklist API
  slug: bijack-ir-blacklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-blacklist-api-openapi.yml
- filename: bijack-ir-customers-api-openapi.yml
  format: yaml
  label: Bijack Customers API
  slug: bijack-ir-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-customers-api-openapi.yml
- filename: bijack-ir-detention-api-openapi.yml
  format: yaml
  label: Bijack Detention API
  slug: bijack-ir-detention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-detention-api-openapi.yml
- filename: bijack-ir-pricing-api-openapi.yml
  format: yaml
  label: Bijack Pricing API
  slug: bijack-ir-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-pricing-api-openapi.yml
- filename: bijack-ir-cargo-api-openapi.yml
  format: yaml
  label: Bijack Cargo API
  slug: bijack-ir-cargo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-cargo-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bijack.ir
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 04:24:46 2027 GMT
  host: bijack.ir
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bijack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bijack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Bijack
provider_slug: bijack-ir
slug: bijack-ir-domain-security
source_filename: bijack-ir-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bijack.ir\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:24:46 2027 GMT\n  hsts: false\ndomains:\n- domain: bijack.ir\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bijack-ir/security/bijack-ir-domain-security.yml
summary_line: TLSv1.3
tags:
- Logistics
- Freight
- Transportation
- Marketplace
- Iran
---
