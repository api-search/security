---
api_specs:
- filename: arweave-account-api-openapi.yml
  format: yaml
  label: Arweave Account API
  slug: arweave-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arweave/openapi/arweave-account-api-openapi.yml
- filename: arweave-pricing-api-openapi.yml
  format: yaml
  label: Arweave Pricing API
  slug: arweave-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arweave/openapi/arweave-pricing-api-openapi.yml
- filename: arweave-service-info-api-openapi.yml
  format: yaml
  label: Arweave Service Info API
  slug: arweave-service-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arweave/openapi/arweave-service-info-api-openapi.yml
- filename: arweave-transaction-data-api-openapi.yml
  format: yaml
  label: Arweave Transaction Data API
  slug: arweave-transaction-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arweave/openapi/arweave-transaction-data-api-openapi.yml
- filename: arweave-upload-api-openapi.yml
  format: yaml
  label: Arweave Upload API
  slug: arweave-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arweave/openapi/arweave-upload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: arweave.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vercel.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 15 14:13:59 2027 GMT
  host: www.arweave.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:46:09 2027 GMT
  host: gql-guide.vercel.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 16:10:56 2027 GMT
  host: arweave.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Arweave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arweave, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Arweave
provider_slug: arweave
slug: arweave-domain-security
source_filename: arweave-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.arweave.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 14:13:59 2027 GMT\n  hsts: null\n- host: gql-guide.vercel.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:46:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: arweave.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 16:10:56 2027 GMT\n  hsts: false\ndomains:\n- domain: arweave.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: vercel.app\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arweave/security/arweave-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Decentralized Storage
- Blockchain
- Permaweb
- Web3
- Data Storage
- GraphQL
---
