---
api_specs:
- filename: sochain-com-account-api-openapi.yml
  format: yaml
  label: sochain-com Account API
  slug: sochain-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain-com/openapi/sochain-com-account-api-openapi.yml
- filename: sochain-com-addresses-api-openapi.yml
  format: yaml
  label: sochain-com Addresses API
  slug: sochain-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain-com/openapi/sochain-com-addresses-api-openapi.yml
- filename: sochain-com-blocks-api-openapi.yml
  format: yaml
  label: sochain-com Blocks API
  slug: sochain-com-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain-com/openapi/sochain-com-blocks-api-openapi.yml
- filename: sochain-com-buckets-api-openapi.yml
  format: yaml
  label: sochain-com Buckets API
  slug: sochain-com-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain-com/openapi/sochain-com-buckets-api-openapi.yml
- filename: sochain-com-charts-api-openapi.yml
  format: yaml
  label: sochain-com Charts API
  slug: sochain-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain-com/openapi/sochain-com-charts-api-openapi.yml
- filename: sochain-com-network-price-api-openapi.yml
  format: yaml
  label: sochain-com Network & price API
  slug: sochain-com-network-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain-com/openapi/sochain-com-network-price-api-openapi.yml
- filename: sochain-com-sochain-api-api-openapi.yml
  format: yaml
  label: sochain-com SoChain API
  slug: sochain-com-sochain-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain-com/openapi/sochain-com-sochain-api-api-openapi.yml
- filename: sochain-com-transactions-api-openapi.yml
  format: yaml
  label: sochain-com Transactions API
  slug: sochain-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain-com/openapi/sochain-com-transactions-api-openapi.yml
- filename: sochain-com-webhooks-api-openapi.yml
  format: yaml
  label: sochain-com Webhooks API
  slug: sochain-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain-com/openapi/sochain-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:support@block.io"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: sochain.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: sochain.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Mar  7 20:58:46 2027 GMT
  host: sochain.com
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
- cert_expires: Mar  7 20:58:46 2027 GMT
  host: dev.sochain.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: sochain-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sochain-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: sochain-com
provider_slug: sochain-com
slug: sochain-com-domain-security
source_filename: sochain-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sochain.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:58:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.sochain.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:58:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sochain.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:support@block.io\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: sochain.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/sochain-com/security/sochain-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Explorer
- Bitcoin
- Litecoin
- Dogecoin
- Zcash
---
