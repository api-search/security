---
api_specs:
- filename: yearn-chains-api-openapi.yml
  format: yaml
  label: Yearn Finance Chains API
  slug: yearn-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yearn/openapi/yearn-chains-api-openapi.yml
- filename: yearn-info-api-openapi.yml
  format: yaml
  label: Yearn Finance Info API
  slug: yearn-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yearn/openapi/yearn-info-api-openapi.yml
- filename: yearn-tvl-api-openapi.yml
  format: yaml
  label: Yearn Finance TVL API
  slug: yearn-tvl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yearn/openapi/yearn-tvl-api-openapi.yml
- filename: yearn-vaults-api-openapi.yml
  format: yaml
  label: Yearn Finance Vaults API
  slug: yearn-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yearn/openapi/yearn-vaults-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yearn.fi
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 22:11:09 2027 GMT
  host: yearn.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 04:13:06 2027 GMT
  host: docs.yearn.fi
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 22:02:21 2027 GMT
  host: kong.yearn.fi
  hsts: false
  https: true
  https_record:
    alpn:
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
name: Yearn Finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yearn Finance, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Yearn Finance
provider_slug: yearn
slug: yearn-domain-security
source_filename: yearn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yearn.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 22:11:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.yearn.fi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 04:13:06 2027 GMT\n  hsts: false\n- host: kong.yearn.fi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:02:21 2027 GMT\n  hsts: false\ndomains:\n- domain: yearn.fi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yearn/security/yearn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DeFi
- Yield Aggregator
- Vault
- EVM
- Web3
- Blockchain
- Finance
---
