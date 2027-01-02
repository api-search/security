---
api_specs:
- filename: spacemesh-accountservice-api-openapi.yml
  format: yaml
  label: Spacemesh AccountService API
  slug: spacemesh-accountservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemesh/openapi/spacemesh-accountservice-api-openapi.yml
- filename: spacemesh-activationservice-api-openapi.yml
  format: yaml
  label: Spacemesh ActivationService API
  slug: spacemesh-activationservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemesh/openapi/spacemesh-activationservice-api-openapi.yml
- filename: spacemesh-layerservice-api-openapi.yml
  format: yaml
  label: Spacemesh LayerService API
  slug: spacemesh-layerservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemesh/openapi/spacemesh-layerservice-api-openapi.yml
- filename: spacemesh-malfeasanceservice-api-openapi.yml
  format: yaml
  label: Spacemesh MalfeasanceService API
  slug: spacemesh-malfeasanceservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemesh/openapi/spacemesh-malfeasanceservice-api-openapi.yml
- filename: spacemesh-networkservice-api-openapi.yml
  format: yaml
  label: Spacemesh NetworkService API
  slug: spacemesh-networkservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemesh/openapi/spacemesh-networkservice-api-openapi.yml
- filename: spacemesh-nodeservice-api-openapi.yml
  format: yaml
  label: Spacemesh NodeService API
  slug: spacemesh-nodeservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemesh/openapi/spacemesh-nodeservice-api-openapi.yml
- filename: spacemesh-rewardservice-api-openapi.yml
  format: yaml
  label: Spacemesh RewardService API
  slug: spacemesh-rewardservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemesh/openapi/spacemesh-rewardservice-api-openapi.yml
- filename: spacemesh-transactionservice-api-openapi.yml
  format: yaml
  label: Spacemesh TransactionService API
  slug: spacemesh-transactionservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacemesh/openapi/spacemesh-transactionservice-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spacemesh.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spacemesh.network
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: spacemesh.io
  https: false
  https_record:
    present: false
- cert_expires: Feb  8 05:26:08 2027 GMT
  host: api.spacemesh.network
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 05:26:08 2027 GMT
  host: testnet-api.spacemesh.network
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spacemesh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spacemesh, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Spacemesh
provider_slug: spacemesh
slug: spacemesh-domain-security
source_filename: spacemesh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spacemesh.io\n  https_record:\n    present: false\n  https: false\n- host: api.spacemesh.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:26:08 2027 GMT\n  hsts: null\n- host: testnet-api.spacemesh.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:26:08 2027 GMT\n  hsts: null\ndomains:\n- domain: spacemesh.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: spacemesh.network\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spacemesh/security/spacemesh-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Crypto Infrastructure
- Blockchain
- Cryptocurrency
- Proof of Space-Time
- Layer 1
- gRPC
- Node API
- Open Source
---
