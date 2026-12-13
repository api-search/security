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
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dnssec: true
  domain: sochain.com
  spf: true
hosts:
- cert_expires: Jan  7 20:43:37 2027 GMT
  host: sochain.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: sochain-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sochain-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: sochain-com
provider_slug: sochain-com
slug: sochain-com-domain-security
source_filename: sochain-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sochain.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 20:43:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sochain.com\n  dnssec: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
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
