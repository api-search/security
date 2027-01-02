---
api_specs:
- filename: polysign-abc-accounts-api-openapi.yml
  format: yaml
  label: PolySign ABC Accounts API
  slug: polysign-abc-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-abc-accounts-api-openapi.yml
- filename: polysign-abc-memorials-api-openapi.yml
  format: yaml
  label: PolySign ABC Memorials API
  slug: polysign-abc-memorials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-abc-memorials-api-openapi.yml
- filename: polysign-abc-signing-api-openapi.yml
  format: yaml
  label: PolySign ABC Signing API
  slug: polysign-abc-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-abc-signing-api-openapi.yml
- filename: polysign-abc-testnet-api-openapi.yml
  format: yaml
  label: PolySign ABC Testnet API
  slug: polysign-abc-testnet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-abc-testnet-api-openapi.yml
- filename: polysign-asset-api-openapi.yml
  format: yaml
  label: PolySign Asset API
  slug: polysign-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-asset-api-openapi.yml
- filename: polysign-authentication-api-openapi.yml
  format: yaml
  label: PolySign Authentication API
  slug: polysign-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-authentication-api-openapi.yml
- filename: polysign-beneficiary-authorization-api-openapi.yml
  format: yaml
  label: PolySign beneficiary authorization API
  slug: polysign-beneficiary-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-beneficiary-authorization-api-openapi.yml
- filename: polysign-book-transfer-api-openapi.yml
  format: yaml
  label: PolySign book transfer API
  slug: polysign-book-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-book-transfer-api-openapi.yml
- filename: polysign-book-transfer-confirmation-api-openapi.yml
  format: yaml
  label: PolySign book transfer confirmation API
  slug: polysign-book-transfer-confirmation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-book-transfer-confirmation-api-openapi.yml
- filename: polysign-escrow-authorization-api-openapi.yml
  format: yaml
  label: PolySign escrow authorization API
  slug: polysign-escrow-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-escrow-authorization-api-openapi.yml
- filename: polysign-investor-api-openapi.yml
  format: yaml
  label: PolySign Investor API
  slug: polysign-investor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-investor-api-openapi.yml
- filename: polysign-order-api-openapi.yml
  format: yaml
  label: PolySign Order API
  slug: polysign-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-order-api-openapi.yml
- filename: polysign-partner-api-openapi.yml
  format: yaml
  label: PolySign Partner API
  slug: polysign-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-partner-api-openapi.yml
- filename: polysign-settlement-api-openapi.yml
  format: yaml
  label: PolySign Settlement API
  slug: polysign-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-settlement-api-openapi.yml
- filename: polysign-settlement-confirmation-api-openapi.yml
  format: yaml
  label: PolySign settlement confirmation API
  slug: polysign-settlement-confirmation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-settlement-confirmation-api-openapi.yml
- filename: polysign-system-api-openapi.yml
  format: yaml
  label: PolySign System API
  slug: polysign-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-system-api-openapi.yml
- filename: polysign-utility-api-openapi.yml
  format: yaml
  label: PolySign Utility API
  slug: polysign-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polysign/openapi/polysign-utility-api-openapi.yml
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
  domain: polysign.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: www.polysign.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.polynet.sandbox.polysign.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PolySign Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PolySign, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PolySign
provider_slug: polysign
slug: polysign-domain-security
source_filename: polysign-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.polysign.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: false\n- host: docs.polynet.sandbox.polysign.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: polysign.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polysign/security/polysign-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Digital Assets
- Blockchain
- Institutional Custody
- Settlement
- Escrow
- Capital Markets
- Payments
- Fintech
- Distributed Ledger
- atomicnet
---
