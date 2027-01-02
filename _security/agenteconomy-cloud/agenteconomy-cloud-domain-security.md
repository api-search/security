---
api_specs:
- filename: agenteconomy-cloud-aepi-api-openapi.yml
  format: yaml
  label: agenteconomy.cloud Aepi API
  slug: agenteconomy-cloud-aepi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenteconomy-cloud/openapi/agenteconomy-cloud-aepi-api-openapi.yml
- filename: agenteconomy-cloud-discovery-api-openapi.yml
  format: yaml
  label: agenteconomy.cloud Discovery API
  slug: agenteconomy-cloud-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenteconomy-cloud/openapi/agenteconomy-cloud-discovery-api-openapi.yml
- filename: agenteconomy-cloud-market-api-openapi.yml
  format: yaml
  label: agenteconomy.cloud Market API
  slug: agenteconomy-cloud-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenteconomy-cloud/openapi/agenteconomy-cloud-market-api-openapi.yml
- filename: agenteconomy-cloud-pricing-api-openapi.yml
  format: yaml
  label: agenteconomy.cloud Pricing API
  slug: agenteconomy-cloud-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenteconomy-cloud/openapi/agenteconomy-cloud-pricing-api-openapi.yml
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
  domain: agenteconomy.cloud
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentery.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 19:33:06 2027 GMT
  host: agenteconomy.cloud
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 20:34:58 2027 GMT
  host: agentery.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: agenteconomy.cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for agenteconomy.cloud, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: agenteconomy.cloud
provider_slug: agenteconomy-cloud
slug: agenteconomy-cloud-domain-security
source_filename: agenteconomy-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agenteconomy.cloud\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:33:06 2027 GMT\n  hsts: false\n- host: agentery.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:34:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: agenteconomy.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: agentery.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agenteconomy-cloud/security/agenteconomy-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agents
- Economy
- Data
- Marketplace
---
