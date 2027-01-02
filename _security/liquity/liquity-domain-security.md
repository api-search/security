---
api_specs:
- filename: liquity-v2-protocol-stats-api-openapi.yml
  format: yaml
  label: Liquity V2 Protocol Stats API
  slug: liquity-v2-protocol-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquity/openapi/liquity-v2-protocol-stats-api-openapi.yml
- filename: liquity-v2-website-data-api-openapi.yml
  format: yaml
  label: Liquity V2 Website Data API
  slug: liquity-v2-website-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquity/openapi/liquity-v2-website-data-api-openapi.yml
- filename: liquity-v2-governance-api-openapi.yml
  format: yaml
  label: Liquity V2 Governance API
  slug: liquity-v2-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquity/openapi/liquity-v2-governance-api-openapi.yml
- filename: liquity-v1-supply-api-openapi.yml
  format: yaml
  label: Liquity V1 Supply API
  slug: liquity-v1-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquity/openapi/liquity-v1-supply-api-openapi.yml
- filename: liquity-v2-governance-api-openapi.yml
  format: yaml
  label: Liquity V2 Governance API
  slug: liquity-v2-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquity/openapi/liquity-v2-governance-api-openapi.yml
- filename: liquity-v2-protocol-stats-api-openapi.yml
  format: yaml
  label: Liquity V2 Protocol Stats API
  slug: liquity-v2-protocol-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquity/openapi/liquity-v2-protocol-stats-api-openapi.yml
- filename: liquity-v2-website-data-api-openapi.yml
  format: yaml
  label: Liquity V2 Website Data API
  slug: liquity-v2-website-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquity/openapi/liquity-v2-website-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - cdn.webflow.com.
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: liquity.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 25 07:52:25 2027 GMT
  host: www.liquity.org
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
- cert_expires: Jan 19 12:47:19 2027 GMT
  host: api.liquity.org
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Liquity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Liquity, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: Liquity
provider_slug: liquity
slug: liquity-domain-security
source_filename: liquity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.liquity.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 07:52:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.liquity.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 12:47:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: liquity.org\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - cdn.webflow.com.\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/liquity/security/liquity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- DeFi
- Decentralized Finance
- Lending
- Stablecoins
- Ethereum
- LUSD
- BOLD
- Liquidity Protocol
---
