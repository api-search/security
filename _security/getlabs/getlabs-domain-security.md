---
api_specs:
- filename: getlabs-appointment-api-openapi.yml
  format: yaml
  label: Getlabs Appointment API
  slug: getlabs-appointment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-appointment-api-openapi.yml
- filename: getlabs-appointment-group-api-openapi.yml
  format: yaml
  label: Getlabs Appointment Group API
  slug: getlabs-appointment-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-appointment-group-api-openapi.yml
- filename: getlabs-appointment-requests-api-openapi.yml
  format: yaml
  label: Getlabs Appointment Requests API
  slug: getlabs-appointment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-appointment-requests-api-openapi.yml
- filename: getlabs-availability-api-openapi.yml
  format: yaml
  label: Getlabs Availability API
  slug: getlabs-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-availability-api-openapi.yml
- filename: getlabs-cancellation-reasons-api-openapi.yml
  format: yaml
  label: Getlabs Cancellation Reasons API
  slug: getlabs-cancellation-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-cancellation-reasons-api-openapi.yml
- filename: getlabs-file-api-openapi.yml
  format: yaml
  label: Getlabs File API
  slug: getlabs-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-file-api-openapi.yml
- filename: getlabs-investigation-api-openapi.yml
  format: yaml
  label: Getlabs Investigation API
  slug: getlabs-investigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-investigation-api-openapi.yml
- filename: getlabs-lab-order-details-api-openapi.yml
  format: yaml
  label: Getlabs Lab Order Details API
  slug: getlabs-lab-order-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-lab-order-details-api-openapi.yml
- filename: getlabs-oauth-api-openapi.yml
  format: yaml
  label: Getlabs OAuth API
  slug: getlabs-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-oauth-api-openapi.yml
- filename: getlabs-patient-api-openapi.yml
  format: yaml
  label: Getlabs Patient API
  slug: getlabs-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-patient-api-openapi.yml
- filename: getlabs-payment-api-openapi.yml
  format: yaml
  label: Getlabs Payment API
  slug: getlabs-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-payment-api-openapi.yml
- filename: getlabs-product-api-openapi.yml
  format: yaml
  label: Getlabs Product API
  slug: getlabs-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-product-api-openapi.yml
- filename: getlabs-service-area-api-openapi.yml
  format: yaml
  label: Getlabs Service Area API
  slug: getlabs-service-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-service-area-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 iodef "mailto:security@getlabs.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: true
  domain: getlabs.com
  spf: true
hosts:
- cert_expires: Feb  9 10:17:54 2027 GMT
  host: getlabs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Getlabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Getlabs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Getlabs
provider_slug: getlabs
slug: getlabs-domain-security
source_filename: getlabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getlabs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 10:17:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getlabs.com\n  dnssec: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 iodef \"mailto:security@getlabs.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getlabs/security/getlabs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Diagnostics
- At-Home Services
---
