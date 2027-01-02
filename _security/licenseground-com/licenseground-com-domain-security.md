---
api_specs:
- filename: licenseground-com-agent-keys-api-openapi.yml
  format: yaml
  label: LicenseGround Agent Keys API
  slug: licenseground-com-agent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-agent-keys-api-openapi.yml
- filename: licenseground-com-agent-topup-api-openapi.yml
  format: yaml
  label: LicenseGround Agent Topup API
  slug: licenseground-com-agent-topup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-agent-topup-api-openapi.yml
- filename: licenseground-com-checkout-api-openapi.yml
  format: yaml
  label: LicenseGround Checkout API
  slug: licenseground-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-checkout-api-openapi.yml
- filename: licenseground-com-compliance-check-api-openapi.yml
  format: yaml
  label: LicenseGround Compliance Check API
  slug: licenseground-com-compliance-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-compliance-check-api-openapi.yml
- filename: licenseground-com-federal-api-openapi.yml
  format: yaml
  label: LicenseGround Federal API
  slug: licenseground-com-federal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-federal-api-openapi.yml
- filename: licenseground-com-health-api-openapi.yml
  format: yaml
  label: LicenseGround Health API
  slug: licenseground-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-health-api-openapi.yml
- filename: licenseground-com-licenseground-api-api-openapi.yml
  format: yaml
  label: LicenseGround LicenseGround API
  slug: licenseground-com-licenseground-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-licenseground-api-api-openapi.yml
- filename: licenseground-com-safety-api-openapi.yml
  format: yaml
  label: LicenseGround Safety API
  slug: licenseground-com-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-safety-api-openapi.yml
- filename: licenseground-com-search-api-openapi.yml
  format: yaml
  label: LicenseGround Search API
  slug: licenseground-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-search-api-openapi.yml
- filename: licenseground-com-stripe-webhook-api-openapi.yml
  format: yaml
  label: LicenseGround Stripe Webhook API
  slug: licenseground-com-stripe-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-stripe-webhook-api-openapi.yml
- filename: licenseground-com-verify-api-openapi.yml
  format: yaml
  label: LicenseGround Verify API
  slug: licenseground-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseground-com/openapi/licenseground-com-verify-api-openapi.yml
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
  domain: licenseground.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 18:57:10 2027 GMT
  host: licenseground.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LicenseGround Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LicenseGround, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LicenseGround
provider_slug: licenseground-com
slug: licenseground-com-domain-security
source_filename: licenseground-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: licenseground.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 18:57:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: licenseground.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/licenseground-com/security/licenseground-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Licensing
- Regulatory
- Artificial Intelligence
- Compliance
- Data
---
