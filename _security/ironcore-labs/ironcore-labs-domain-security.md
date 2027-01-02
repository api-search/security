---
api_specs:
- filename: ironcore-labs-configuration-assignment-api-openapi.yml
  format: yaml
  label: IronCore Labs Configuration Assignment API
  slug: ironcore-labs-configuration-assignment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironcore-labs/openapi/ironcore-labs-configuration-assignment-api-openapi.yml
- filename: ironcore-labs-kms-configuration-api-openapi.yml
  format: yaml
  label: IronCore Labs KMS Configuration API
  slug: ironcore-labs-kms-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironcore-labs/openapi/ironcore-labs-kms-configuration-api-openapi.yml
- filename: ironcore-labs-tag-api-openapi.yml
  format: yaml
  label: IronCore Labs Tag API
  slug: ironcore-labs-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironcore-labs/openapi/ironcore-labs-tag-api-openapi.yml
- filename: ironcore-labs-tenant-api-openapi.yml
  format: yaml
  label: IronCore Labs Tenant API
  slug: ironcore-labs-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironcore-labs/openapi/ironcore-labs-tenant-api-openapi.yml
- filename: ironcore-labs-tenant-secret-api-openapi.yml
  format: yaml
  label: IronCore Labs Tenant Secret API
  slug: ironcore-labs-tenant-secret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ironcore-labs/openapi/ironcore-labs-tenant-secret-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ironcorelabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - microsoft
hosts:
- cert_expires: Mar 10 08:48:46 2027 GMT
  host: ironcorelabs.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IronCore Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IronCore Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: IronCore Labs
provider_slug: ironcore-labs
slug: ironcore-labs-domain-security
source_filename: ironcore-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ironcorelabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 08:48:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: ironcorelabs.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/ironcore-labs/security/ironcore-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Encryption
- Privacy
- Security
- Application-Layer Encryption
- Key Management
- Cryptography
- Artificial Intelligence
- Software-as-a-Service
---
