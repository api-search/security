---
api_specs:
- filename: converly-io-action-types-api-openapi.yml
  format: yaml
  label: Converly Action Types API
  slug: converly-io-action-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-action-types-api-openapi.yml
- filename: converly-io-billing-api-openapi.yml
  format: yaml
  label: Converly Billing API
  slug: converly-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-billing-api-openapi.yml
- filename: converly-io-destination-types-api-openapi.yml
  format: yaml
  label: Converly Destination Types API
  slug: converly-io-destination-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-destination-types-api-openapi.yml
- filename: converly-io-destinations-api-openapi.yml
  format: yaml
  label: Converly Destinations API
  slug: converly-io-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-destinations-api-openapi.yml
- filename: converly-io-events-api-openapi.yml
  format: yaml
  label: Converly Events API
  slug: converly-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-events-api-openapi.yml
- filename: converly-io-flows-api-openapi.yml
  format: yaml
  label: Converly Flows API
  slug: converly-io-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-flows-api-openapi.yml
- filename: converly-io-handoffs-api-openapi.yml
  format: yaml
  label: Converly Handoffs API
  slug: converly-io-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-handoffs-api-openapi.yml
- filename: converly-io-invoices-api-openapi.yml
  format: yaml
  label: Converly Invoices API
  slug: converly-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-invoices-api-openapi.yml
- filename: converly-io-plans-api-openapi.yml
  format: yaml
  label: Converly Plans API
  slug: converly-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-plans-api-openapi.yml
- filename: converly-io-signup-api-openapi.yml
  format: yaml
  label: Converly Signup API
  slug: converly-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-signup-api-openapi.yml
- filename: converly-io-site-integrations-api-openapi.yml
  format: yaml
  label: Converly Site Integrations API
  slug: converly-io-site-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-site-integrations-api-openapi.yml
- filename: converly-io-sites-api-openapi.yml
  format: yaml
  label: Converly Sites API
  slug: converly-io-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-sites-api-openapi.yml
- filename: converly-io-subscription-api-openapi.yml
  format: yaml
  label: Converly Subscription API
  slug: converly-io-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-subscription-api-openapi.yml
- filename: converly-io-test-event-api-openapi.yml
  format: yaml
  label: Converly Test Event API
  slug: converly-io-test-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-test-event-api-openapi.yml
- filename: converly-io-trigger-types-api-openapi.yml
  format: yaml
  label: Converly Trigger Types API
  slug: converly-io-trigger-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-trigger-types-api-openapi.yml
- filename: converly-io-usage-api-openapi.yml
  format: yaml
  label: Converly Usage API
  slug: converly-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/converly-io/openapi/converly-io-usage-api-openapi.yml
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
  domain: converly.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 15:59:26 2027 GMT
  host: converly.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 09:20:01 2027 GMT
  host: developers.converly.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 02:51:30 2027 GMT
  host: app.converly.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Converly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Converly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Converly
provider_slug: converly-io
slug: converly-io-domain-security
source_filename: converly-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: converly.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 15:59:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.converly.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 09:20:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.converly.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 02:51:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: converly.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/converly-io/security/converly-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Conversion Tracking
- Marketing
- Advertising
- Analytics
- MCP
- REST API
---
