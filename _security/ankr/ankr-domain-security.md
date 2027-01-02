---
api_specs:
- filename: ankr-metrics-api-openapi.yml
  format: yaml
  label: ankr Metrics API
  slug: ankr-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-metrics-api-openapi.yml
- filename: ankr-nft-api-openapi.yml
  format: yaml
  label: ankr NFT API
  slug: ankr-nft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-nft-api-openapi.yml
- filename: ankr-query-api-openapi.yml
  format: yaml
  label: ankr Query API
  slug: ankr-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-query-api-openapi.yml
- filename: ankr-ratio-api-openapi.yml
  format: yaml
  label: ankr Ratio API
  slug: ankr-ratio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-ratio-api-openapi.yml
- filename: ankr-tasks-api-openapi.yml
  format: yaml
  label: ankr Tasks API
  slug: ankr-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-tasks-api-openapi.yml
- filename: ankr-token-api-openapi.yml
  format: yaml
  label: ankr Token API
  slug: ankr-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-token-api-openapi.yml
- filename: ankr-validators-api-openapi.yml
  format: yaml
  label: ankr Validators API
  slug: ankr-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ankr/openapi/ankr-validators-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ankr.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ankrscan.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 15 09:04:22 2027 GMT
  host: www.ankr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: ankrscan.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 12:41:17 2027 GMT
  host: rpc.ankr.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ankr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ankr, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ankr
provider_slug: ankr
slug: ankr-domain-security
source_filename: ankr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ankr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 09:04:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ankrscan.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: false\n- host: rpc.ankr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:41:17 2027 GMT\n  hsts: null\ndomains:\n- domain: ankr.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ankrscan.io\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ankr/security/ankr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Web3
- EVM
- NFT
- Real-Time
- Ethereum
---
