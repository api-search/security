---
api_specs:
- filename: curve-finance-crvusd-api-openapi.yml
  format: yaml
  label: Curve Finance Crv USD API
  slug: curve-finance-crvusd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curve-finance/openapi/curve-finance-crvusd-api-openapi.yml
- filename: curve-finance-deprecated-api-openapi.yml
  format: yaml
  label: Curve Finance Deprecated API
  slug: curve-finance-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curve-finance/openapi/curve-finance-deprecated-api-openapi.yml
- filename: curve-finance-gauges-api-openapi.yml
  format: yaml
  label: Curve Finance Gauges API
  slug: curve-finance-gauges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curve-finance/openapi/curve-finance-gauges-api-openapi.yml
- filename: curve-finance-lending-api-openapi.yml
  format: yaml
  label: Curve Finance Lending API
  slug: curve-finance-lending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curve-finance/openapi/curve-finance-lending-api-openapi.yml
- filename: curve-finance-misc-api-openapi.yml
  format: yaml
  label: Curve Finance Misc API
  slug: curve-finance-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curve-finance/openapi/curve-finance-misc-api-openapi.yml
- filename: curve-finance-pools-api-openapi.yml
  format: yaml
  label: Curve Finance Pools API
  slug: curve-finance-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curve-finance/openapi/curve-finance-pools-api-openapi.yml
- filename: curve-finance-tokens-api-openapi.yml
  format: yaml
  label: Curve Finance Tokens API
  slug: curve-finance-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curve-finance/openapi/curve-finance-tokens-api-openapi.yml
- filename: curve-finance-volumes-and-apys-api-openapi.yml
  format: yaml
  label: Curve Finance Volumes and APYs API
  slug: curve-finance-volumes-and-apys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curve-finance/openapi/curve-finance-volumes-and-apys-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: curve.finance
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@worldethicaldata.org"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: curve.fi
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 14:40:01 2027 GMT
  host: www.curve.finance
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
- cert_expires: Feb 15 15:06:12 2027 GMT
  host: curve.fi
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
- cert_expires: Feb 25 14:40:01 2027 GMT
  host: docs.curve.finance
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Curve Finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Curve Finance, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Curve Finance
provider_slug: curve-finance
slug: curve-finance-domain-security
source_filename: curve-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.curve.finance\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:40:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: curve.fi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 15:06:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.curve.finance\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:40:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: curve.finance\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue\
  \ \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: curve.fi\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@worldethicaldata.org\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/curve-finance/security/curve-finance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Web3
- DeFi
- Decentralized Exchange
- AMM
- Stablecoins
- Pegged Assets
- Multi-Chain
- Open Source
---
