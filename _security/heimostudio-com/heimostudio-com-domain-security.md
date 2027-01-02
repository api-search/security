---
api_specs:
- filename: heimostudio-com-crypto-api-openapi.yml
  format: yaml
  label: Heimo Studio Crypto API
  slug: heimostudio-com-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-crypto-api-openapi.yml
- filename: heimostudio-com-demand-capture-api-openapi.yml
  format: yaml
  label: Heimo Studio Demand Capture API
  slug: heimostudio-com-demand-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-demand-capture-api-openapi.yml
- filename: heimostudio-com-due-diligence-api-openapi.yml
  format: yaml
  label: Heimo Studio Due Diligence API
  slug: heimostudio-com-due-diligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-due-diligence-api-openapi.yml
- filename: heimostudio-com-einvoice-api-openapi.yml
  format: yaml
  label: Heimo Studio Einvoice API
  slug: heimostudio-com-einvoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-einvoice-api-openapi.yml
- filename: heimostudio-com-eudr-api-openapi.yml
  format: yaml
  label: Heimo Studio Eudr API
  slug: heimostudio-com-eudr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-eudr-api-openapi.yml
- filename: heimostudio-com-financials-api-openapi.yml
  format: yaml
  label: Heimo Studio Financials API
  slug: heimostudio-com-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-financials-api-openapi.yml
- filename: heimostudio-com-iban-api-openapi.yml
  format: yaml
  label: Heimo Studio Iban API
  slug: heimostudio-com-iban-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-iban-api-openapi.yml
- filename: heimostudio-com-kyb-api-openapi.yml
  format: yaml
  label: Heimo Studio Kyb API
  slug: heimostudio-com-kyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-kyb-api-openapi.yml
- filename: heimostudio-com-peppol-api-openapi.yml
  format: yaml
  label: Heimo Studio Peppol API
  slug: heimostudio-com-peppol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-peppol-api-openapi.yml
- filename: heimostudio-com-tenders-api-openapi.yml
  format: yaml
  label: Heimo Studio Tenders API
  slug: heimostudio-com-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-tenders-api-openapi.yml
- filename: heimostudio-com-vat-api-openapi.yml
  format: yaml
  label: Heimo Studio Vat API
  slug: heimostudio-com-vat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-vat-api-openapi.yml
- filename: heimostudio-com-x402-api-openapi.yml
  format: yaml
  label: Heimo Studio X402 API
  slug: heimostudio-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heimostudio-com/openapi/heimostudio-com-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: heimostudio.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 19:09:13 2027 GMT
  host: heimostudio.com
  hsts: false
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
name: Heimo Studio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Heimo Studio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Heimo Studio
provider_slug: heimostudio-com
slug: heimostudio-com-domain-security
source_filename: heimostudio-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heimostudio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:09:13 2027 GMT\n  hsts: false\ndomains:\n- domain: heimostudio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heimostudio-com/security/heimostudio-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Compliance
- Verification
- API
- AI
- Finance
---
