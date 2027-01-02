---
api_specs:
- filename: maddegen-art-pump-cortex-api-openapi.yml
  format: yaml
  label: maddegen-art Pump Cortex API
  slug: maddegen-art-pump-cortex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddegen-art/openapi/maddegen-art-pump-cortex-api-openapi.yml
- filename: maddegen-art-chain-cortex-api-openapi.yml
  format: yaml
  label: maddegen-art Chain Cortex API
  slug: maddegen-art-chain-cortex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddegen-art/openapi/maddegen-art-chain-cortex-api-openapi.yml
- filename: maddegen-art-forensics-lobe-api-openapi.yml
  format: yaml
  label: maddegen-art Forensics Lobe API
  slug: maddegen-art-forensics-lobe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddegen-art/openapi/maddegen-art-forensics-lobe-api-openapi.yml
- filename: maddegen-art-hub-api-openapi.yml
  format: yaml
  label: maddegen-art Hub API
  slug: maddegen-art-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddegen-art/openapi/maddegen-art-hub-api-openapi.yml
- filename: maddegen-art-knowledge-cortex-api-openapi.yml
  format: yaml
  label: maddegen-art Knowledge Cortex API
  slug: maddegen-art-knowledge-cortex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddegen-art/openapi/maddegen-art-knowledge-cortex-api-openapi.yml
- filename: maddegen-art-liquidity-lobe-api-openapi.yml
  format: yaml
  label: maddegen-art Liquidity Lobe API
  slug: maddegen-art-liquidity-lobe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddegen-art/openapi/maddegen-art-liquidity-lobe-api-openapi.yml
- filename: maddegen-art-market-stem-api-openapi.yml
  format: yaml
  label: maddegen-art Market Stem API
  slug: maddegen-art-market-stem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddegen-art/openapi/maddegen-art-market-stem-api-openapi.yml
- filename: maddegen-art-risk-amygdala-api-openapi.yml
  format: yaml
  label: maddegen-art Risk Amygdala API
  slug: maddegen-art-risk-amygdala-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddegen-art/openapi/maddegen-art-risk-amygdala-api-openapi.yml
- filename: maddegen-art-utility-cerebellum-api-openapi.yml
  format: yaml
  label: maddegen-art Utility Cerebellum API
  slug: maddegen-art-utility-cerebellum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddegen-art/openapi/maddegen-art-utility-cerebellum-api-openapi.yml
- filename: maddegen-art-web-senses-api-openapi.yml
  format: yaml
  label: maddegen-art Web Senses API
  slug: maddegen-art-web-senses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddegen-art/openapi/maddegen-art-web-senses-api-openapi.yml
- filename: maddegen-art-world-map-api-openapi.yml
  format: yaml
  label: maddegen-art World Map API
  slug: maddegen-art-world-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maddegen-art/openapi/maddegen-art-world-map-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: maddegen.art
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: augur-trade.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 21:27:08 2027 GMT
  host: maddegen.art
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 21:52:48 2027 GMT
  host: augur-trade.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: maddegen-art Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for maddegen-art, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: maddegen-art
provider_slug: maddegen-art
slug: maddegen-art-domain-security
source_filename: maddegen-art-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: maddegen.art\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 21:27:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: augur-trade.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 21:52:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: maddegen.art\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: augur-trade.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maddegen-art/security/maddegen-art-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
