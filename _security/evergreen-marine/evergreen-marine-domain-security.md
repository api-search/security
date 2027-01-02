---
api_specs:
- filename: evergreen-marine-an-publisher-endpoints-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. AN Publisher Endpoints API
  slug: evergreen-marine-an-publisher-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-an-publisher-endpoints-api-openapi.yml
- filename: evergreen-marine-an-subscriber-endpoints-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. AN Subscriber Endpoints API
  slug: evergreen-marine-an-subscriber-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-an-subscriber-endpoints-api-openapi.yml
- filename: evergreen-marine-booking-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. Booking API
  slug: evergreen-marine-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-booking-api-openapi.yml
- filename: evergreen-marine-events-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. Events API
  slug: evergreen-marine-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-events-api-openapi.yml
- filename: evergreen-marine-issuance-response-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. Issuance Response API
  slug: evergreen-marine-issuance-response-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-issuance-response-api-openapi.yml
- filename: evergreen-marine-notifications-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. Notifications API
  slug: evergreen-marine-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-notifications-api-openapi.yml
- filename: evergreen-marine-point-to-point-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. Point To Point API
  slug: evergreen-marine-point-to-point-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-point-to-point-api-openapi.yml
- filename: evergreen-marine-port-schedule-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. Port Schedule API
  slug: evergreen-marine-port-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-port-schedule-api-openapi.yml
- filename: evergreen-marine-shipping-instructions-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. Shipping Instructions API
  slug: evergreen-marine-shipping-instructions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-shipping-instructions-api-openapi.yml
- filename: evergreen-marine-subscriptions-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. Subscriptions API
  slug: evergreen-marine-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-subscriptions-api-openapi.yml
- filename: evergreen-marine-surrender-requests-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. Surrender Requests API
  slug: evergreen-marine-surrender-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-surrender-requests-api-openapi.yml
- filename: evergreen-marine-transport-document-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. Transport Document API
  slug: evergreen-marine-transport-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-transport-document-api-openapi.yml
- filename: evergreen-marine-vessel-schedule-api-openapi.yml
  format: yaml
  label: Evergreen Marine Corp. Vessel Schedule API
  slug: evergreen-marine-vessel-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergreen-marine/openapi/evergreen-marine-vessel-schedule-api-openapi.yml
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
  domain: evergreen-marine.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shipmentlink.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
hosts:
- host: www.evergreen-marine.com
  https: false
  https_record:
    present: false
- host: www.shipmentlink.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Evergreen Marine Corp. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Evergreen Marine Corp., probed live across 2 host(s) and 2 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Evergreen Marine Corp.
provider_slug: evergreen-marine
slug: evergreen-marine-domain-security
source_filename: evergreen-marine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.evergreen-marine.com\n  https_record:\n    present: false\n  https: false\n- host: www.shipmentlink.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: evergreen-marine.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: shipmentlink.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evergreen-marine/security/evergreen-marine-domain-security.yml
summary_line: DMARC
tags:
- Company
- Container Shipping
- Logistics
- Maritime
- Shipping
- Supply Chain
- Track and Trace
- Taiwan
---
