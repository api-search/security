---
api_specs:
- filename: celsius-network-kyc-api-openapi.yml
  format: yaml
  label: Celsius Network KYC API
  slug: celsius-network-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celsius-network/openapi/celsius-network-kyc-api-openapi.yml
- filename: celsius-network-users-api-openapi.yml
  format: yaml
  label: Celsius Network Users API
  slug: celsius-network-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celsius-network/openapi/celsius-network-users-api-openapi.yml
- filename: celsius-network-utility-api-openapi.yml
  format: yaml
  label: Celsius Network Utility API
  slug: celsius-network-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celsius-network/openapi/celsius-network-utility-api-openapi.yml
- filename: celsius-network-wallet-api-openapi.yml
  format: yaml
  label: Celsius Network Wallet API
  slug: celsius-network-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celsius-network/openapi/celsius-network-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:devops@celsius.network"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: celsius.network
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
- bimi: true
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:security@postman.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: postman.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - postman
  - stripe
  - zoom
hosts:
- cert_expires: Mar 10 04:29:00 2027 GMT
  host: celsius.network
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 14:59:30 2027 GMT
  host: www.postman.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: wallet-api.celsius.network
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Celsius Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Celsius Network, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Celsius Network
provider_slug: celsius-network
slug: celsius-network-domain-security
source_filename: celsius-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: celsius.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 04:29:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.postman.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:59:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: wallet-api.celsius.network\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: celsius.network\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:devops@celsius.network\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: postman.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:security@postman.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - postman\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/celsius-network/security/celsius-network-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Digital Assets
- Financial Services
- Lending
- Custody
- Wallets
- Interest
- KYC
- Retired
---
