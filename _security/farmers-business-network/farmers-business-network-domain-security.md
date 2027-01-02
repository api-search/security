---
api_specs:
- filename: farmers-business-network-openapi.yml
  format: yaml
  label: FBN Direct Inputs Marketplace
  slug: fbn-direct-inputs-marketplace
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-business-network/openapi/_original/farmers-business-network-openapi.yml
- filename: farmers-business-network-openapi.yml
  format: yaml
  label: FBN Analytics and Insights
  slug: fbn-analytics
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-business-network/openapi/_original/farmers-business-network-openapi.yml
- filename: farmers-business-network-openapi.yml
  format: yaml
  label: FBN Crop Marketing
  slug: fbn-crop-marketing
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-business-network/openapi/_original/farmers-business-network-openapi.yml
- filename: farmers-business-network-openapi.yml
  format: yaml
  label: FBN Finance
  slug: fbn-finance
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-business-network/openapi/_original/farmers-business-network-openapi.yml
- filename: farmers-business-network-openapi.yml
  format: yaml
  label: Norm AI Advisor
  slug: norm-ai-advisor
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-business-network/openapi/_original/farmers-business-network-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fbn.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - ahrefs
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: www.fbn.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Farmers Business Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Farmers Business Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Farmers Business Network
provider_slug: farmers-business-network
slug: farmers-business-network-domain-security
source_filename: farmers-business-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fbn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fbn.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - ahrefs\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farmers-business-network/security/farmers-business-network-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AgTech
- Agriculture
- Marketplace
- Farm Analytics
- AI Advisor
- Data
- Farming
---
