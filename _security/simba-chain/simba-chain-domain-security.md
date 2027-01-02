---
api_specs:
- filename: simba-chain-authentication-api-openapi.yml
  format: yaml
  label: SIMBA Chain Authentication API
  slug: simba-chain-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-authentication-api-openapi.yml
- filename: simba-chain-bulk-users-import-requests-api-openapi.yml
  format: yaml
  label: SIMBA Chain Bulk Users Import Requests API
  slug: simba-chain-bulk-users-import-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-bulk-users-import-requests-api-openapi.yml
- filename: simba-chain-deviceappadmin-api-openapi.yml
  format: yaml
  label: SIMBA Chain Device App Admin API
  slug: simba-chain-deviceappadmin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-deviceappadmin-api-openapi.yml
- filename: simba-chain-deviceappregistration-api-openapi.yml
  format: yaml
  label: SIMBA Chain Device App Registration API
  slug: simba-chain-deviceappregistration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-deviceappregistration-api-openapi.yml
- filename: simba-chain-domains-api-openapi.yml
  format: yaml
  label: SIMBA Chain Domains API
  slug: simba-chain-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-domains-api-openapi.yml
- filename: simba-chain-events-api-openapi.yml
  format: yaml
  label: SIMBA Chain Events API
  slug: simba-chain-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-events-api-openapi.yml
- filename: simba-chain-invites-api-openapi.yml
  format: yaml
  label: SIMBA Chain Invites API
  slug: simba-chain-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-invites-api-openapi.yml
- filename: simba-chain-organisations-api-openapi.yml
  format: yaml
  label: SIMBA Chain Organisations API
  slug: simba-chain-organisations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-organisations-api-openapi.yml
- filename: simba-chain-passkeys-api-openapi.yml
  format: yaml
  label: SIMBA Chain Passkeys API
  slug: simba-chain-passkeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-passkeys-api-openapi.yml
- filename: simba-chain-permissions-api-openapi.yml
  format: yaml
  label: SIMBA Chain Permissions API
  slug: simba-chain-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-permissions-api-openapi.yml
- filename: simba-chain-probes-api-openapi.yml
  format: yaml
  label: SIMBA Chain Probes API
  slug: simba-chain-probes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-probes-api-openapi.yml
- filename: simba-chain-roles-api-openapi.yml
  format: yaml
  label: SIMBA Chain Roles API
  slug: simba-chain-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-roles-api-openapi.yml
- filename: simba-chain-serviceadmin-api-openapi.yml
  format: yaml
  label: SIMBA Chain Service Admin API
  slug: simba-chain-serviceadmin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-serviceadmin-api-openapi.yml
- filename: simba-chain-templates-api-openapi.yml
  format: yaml
  label: SIMBA Chain Templates API
  slug: simba-chain-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-templates-api-openapi.yml
- filename: simba-chain-users-api-openapi.yml
  format: yaml
  label: SIMBA Chain Users API
  slug: simba-chain-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-users-api-openapi.yml
- filename: simba-chain-client-credentials-api-openapi.yml
  format: yaml
  label: SIMBA Chain Client Credentials API
  slug: simba-chain-client-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-client-credentials-api-openapi.yml
- filename: simba-chain-two-factor-api-openapi.yml
  format: yaml
  label: SIMBA Chain Two Factor API
  slug: simba-chain-two-factor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simba-chain/openapi/simba-chain-two-factor-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "buypass.com"
  - 0 issue "buypass.no"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: simbachain.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 16 20:25:47 2027 GMT
  host: simbachain.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 00:34:56 2027 GMT
  host: docs.simbachain.com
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
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: blocks.simbachain.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SIMBA Chain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SIMBA Chain, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SIMBA Chain
provider_slug: simba-chain
slug: simba-chain-domain-security
source_filename: simba-chain-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simbachain.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 20:25:47 2027 GMT\n  hsts: false\n- host: docs.simbachain.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 00:34:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: blocks.simbachain.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: simbachain.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"buypass.com\"\n  - 0 issue \"buypass.no\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - amazon-ses\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simba-chain/security/simba-chain-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Blockchain
- Supply Chain
- Traceability
- Digital Product Passport
- Smart Contracts
- Identity
- Verifiable Credentials
- Defense
- Government
- Data Management
---
