---
api_specs:
- filename: senlay-cloud-agents-api-openapi.yml
  format: yaml
  label: Senlay Agents API
  slug: senlay-cloud-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-agents-api-openapi.yml
- filename: senlay-cloud-layer-stack-api-openapi.yml
  format: yaml
  label: Senlay Layer Stack API
  slug: senlay-cloud-layer-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-layer-stack-api-openapi.yml
- filename: senlay-cloud-physical-world-model-api-openapi.yml
  format: yaml
  label: Senlay Physical World Model API
  slug: senlay-cloud-physical-world-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-physical-world-model-api-openapi.yml
- filename: senlay-cloud-public-api-openapi.yml
  format: yaml
  label: Senlay Public API
  slug: senlay-cloud-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-public-api-openapi.yml
- filename: senlay-cloud-risk-events-api-openapi.yml
  format: yaml
  label: Senlay Risk Events API
  slug: senlay-cloud-risk-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-risk-events-api-openapi.yml
- filename: senlay-cloud-trial-api-openapi.yml
  format: yaml
  label: Senlay Trial API
  slug: senlay-cloud-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senlay-cloud/openapi/senlay-cloud-trial-api-openapi.yml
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
  domain: senlay.cloud
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 17:10:29 2027 GMT
  host: senlay.cloud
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
name: Senlay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Senlay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Senlay
provider_slug: senlay-cloud
slug: senlay-cloud-domain-security
source_filename: senlay-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: senlay.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:10:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: senlay.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/senlay-cloud/security/senlay-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Physical-World
- Artificial Intelligence
- Robotics
- Sensors
- Data Intelligence
---
