---
api_specs:
- filename: nmfta-carrier-api-standards-api-openapi.yml
  format: yaml
  label: NMFTA Carrier API Standards API
  slug: nmfta-carrier-api-standards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmfta/openapi/nmfta-carrier-api-standards-api-openapi.yml
- filename: nmfta-document-management-api-openapi.yml
  format: yaml
  label: NMFTA Document Management API
  slug: nmfta-document-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmfta/openapi/nmfta-document-management-api-openapi.yml
- filename: nmfta-events-api-openapi.yml
  format: yaml
  label: NMFTA Events API
  slug: nmfta-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmfta/openapi/nmfta-events-api-openapi.yml
- filename: nmfta-in-transit-visibility-api-api-openapi.yml
  format: yaml
  label: NMFTA In Transit Visibility API
  slug: nmfta-in-transit-visibility-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmfta/openapi/nmfta-in-transit-visibility-api-api-openapi.yml
- filename: nmfta-invoice-management-api-openapi.yml
  format: yaml
  label: NMFTA Invoice Management API
  slug: nmfta-invoice-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmfta/openapi/nmfta-invoice-management-api-openapi.yml
- filename: nmfta-preliminary-freight-charges-api-openapi.yml
  format: yaml
  label: NMFTA Preliminary Freight Charges API
  slug: nmfta-preliminary-freight-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmfta/openapi/nmfta-preliminary-freight-charges-api-openapi.yml
- filename: nmfta-rate-quote-api-standards-api-openapi.yml
  format: yaml
  label: NMFTA Rate Quote API Standards API
  slug: nmfta-rate-quote-api-standards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmfta/openapi/nmfta-rate-quote-api-standards-api-openapi.yml
- filename: nmfta-subscriptions-api-openapi.yml
  format: yaml
  label: NMFTA Subscriptions API
  slug: nmfta-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmfta/openapi/nmfta-subscriptions-api-openapi.yml
- filename: nmfta-webhooks-api-openapi.yml
  format: yaml
  label: NMFTA Webhooks API
  slug: nmfta-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmfta/openapi/nmfta-webhooks-api-openapi.yml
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
  domain: nmfta.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 12 14:03:18 2027 GMT
  host: www.nmfta.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 14:03:18 2027 GMT
  host: nmfta.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 10:26:11 2027 GMT
  host: dsdc.nmfta.org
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NMFTA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NMFTA, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: NMFTA
provider_slug: nmfta
slug: nmfta-domain-security
source_filename: nmfta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nmfta.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:03:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: nmfta.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:03:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dsdc.nmfta.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 10:26:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nmfta.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nmfta/security/nmfta-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Standards
- DSDC
- Digital FTL Council
- Digital LTL Council
- Freight
- Full Truckload
- LTL
- Logistics
- NMFTA
- OpenAPI
- Standards
- Standards Body
- Supply Chain
- Transportation
- Trucking
---
