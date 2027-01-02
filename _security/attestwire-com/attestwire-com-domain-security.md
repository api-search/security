---
api_specs:
- filename: attestwire-com-billing-api-openapi.yml
  format: yaml
  label: Attestwire Billing API
  slug: attestwire-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-billing-api-openapi.yml
- filename: attestwire-com-diagnose-api-openapi.yml
  format: yaml
  label: Attestwire Diagnose API
  slug: attestwire-com-diagnose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-diagnose-api-openapi.yml
- filename: attestwire-com-invoices-api-openapi.yml
  format: yaml
  label: Attestwire Invoices API
  slug: attestwire-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-invoices-api-openapi.yml
- filename: attestwire-com-keys-api-openapi.yml
  format: yaml
  label: Attestwire Keys API
  slug: attestwire-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-keys-api-openapi.yml
- filename: attestwire-com-meta-api-openapi.yml
  format: yaml
  label: Attestwire Meta API
  slug: attestwire-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-meta-api-openapi.yml
- filename: attestwire-com-peppol-api-openapi.yml
  format: yaml
  label: Attestwire Peppol API
  slug: attestwire-com-peppol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-peppol-api-openapi.yml
- filename: attestwire-com-recipient-api-openapi.yml
  format: yaml
  label: Attestwire Recipient API
  slug: attestwire-com-recipient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-recipient-api-openapi.yml
- filename: attestwire-com-records-api-openapi.yml
  format: yaml
  label: Attestwire Records API
  slug: attestwire-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-records-api-openapi.yml
- filename: attestwire-com-vat-api-openapi.yml
  format: yaml
  label: Attestwire Vat API
  slug: attestwire-com-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attestwire-com/openapi/attestwire-com-vat-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: attestwire.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 04:32:13 2027 GMT
  host: attestwire.com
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
- cert_expires: Mar  5 19:05:03 2027 GMT
  host: api.attestwire.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Attestwire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Attestwire, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Attestwire
provider_slug: attestwire-com
slug: attestwire-com-domain-security
source_filename: attestwire-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: attestwire.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:32:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.attestwire.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 19:05:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: attestwire.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/attestwire-com/security/attestwire-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Attestwire
- E-invoice
- Validation
- XRechnung
- Peppol
- MCP
---
