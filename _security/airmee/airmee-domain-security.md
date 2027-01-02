---
api_specs:
- filename: airmee-collection-point-deliveries-api-openapi.yml
  format: yaml
  label: Airmee Collection Point Deliveries API
  slug: airmee-collection-point-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airmee/openapi/airmee-collection-point-deliveries-api-openapi.yml
- filename: airmee-home-deliveries-api-openapi.yml
  format: yaml
  label: Airmee Home Deliveries API
  slug: airmee-home-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airmee/openapi/airmee-home-deliveries-api-openapi.yml
- filename: airmee-parcel-locker-deliveries-api-openapi.yml
  format: yaml
  label: Airmee Parcel Locker Deliveries API
  slug: airmee-parcel-locker-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airmee/openapi/airmee-parcel-locker-deliveries-api-openapi.yml
- filename: airmee-returns-api-openapi.yml
  format: yaml
  label: Airmee Returns API
  slug: airmee-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airmee/openapi/airmee-returns-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "certainly.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: airmee.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Jun 22 17:07:42 2027 GMT
  host: airmee.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: integration.docs.airmee.com.s3-website-eu-west-1.amazonaws.com
  https: false
  https_record:
    present: false
- cert_expires: Jun 22 17:07:42 2027 GMT
  host: api.airmee.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Airmee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airmee, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Airmee
provider_slug: airmee
slug: airmee-domain-security
source_filename: airmee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: airmee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 17:07:42 2027 GMT\n  hsts: false\n- host: integration.docs.airmee.com.s3-website-eu-west-1.amazonaws.com\n  https_record:\n    present: false\n  https: false\n- host: api.airmee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 17:07:42 2027 GMT\n  hsts: null\ndomains:\n- domain: airmee.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"certainly.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airmee/security/airmee-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Logistics
- Last Mile Delivery
- Shipping
- Parcel Delivery
- Parcel Lockers
- Returns
- E-Commerce
- Same-Day Delivery
- Sweden
- Carrier
---
