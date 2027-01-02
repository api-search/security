---
api_specs:
- filename: clearhouse-sh-evidence-api-openapi.yml
  format: yaml
  label: Clearhouse Evidence API
  slug: clearhouse-sh-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearhouse-sh/openapi/clearhouse-sh-evidence-api-openapi.yml
- filename: clearhouse-sh-index-api-openapi.yml
  format: yaml
  label: Clearhouse Index API
  slug: clearhouse-sh-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearhouse-sh/openapi/clearhouse-sh-index-api-openapi.yml
- filename: clearhouse-sh-receipts-api-openapi.yml
  format: yaml
  label: Clearhouse Receipts API
  slug: clearhouse-sh-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearhouse-sh/openapi/clearhouse-sh-receipts-api-openapi.yml
- filename: clearhouse-sh-service-api-openapi.yml
  format: yaml
  label: Clearhouse Service API
  slug: clearhouse-sh-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearhouse-sh/openapi/clearhouse-sh-service-api-openapi.yml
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
  domain: clearhouse.sh
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: clearhouse.sh
  https: false
  https_record:
    present: false
- host: api.clearhouse.sh
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Clearhouse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clearhouse, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Clearhouse
provider_slug: clearhouse-sh
slug: clearhouse-sh-domain-security
source_filename: clearhouse-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clearhouse.sh\n  https_record:\n    present: false\n  https: false\n- host: api.clearhouse.sh\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: clearhouse.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clearhouse-sh/security/clearhouse-sh-domain-security.yml
summary_line: DMARC
tags:
- Agent Registry
- Call Routing
- Signed Receipts
- Pay-per-call
- MCP
- A2A
---
