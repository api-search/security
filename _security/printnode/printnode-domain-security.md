---
api_specs:
- filename: printnode-account-api-openapi.yml
  format: yaml
  label: PrintNode Account API
  slug: printnode-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printnode/openapi/printnode-account-api-openapi.yml
- filename: printnode-api-keys-api-openapi.yml
  format: yaml
  label: PrintNode API Keys API
  slug: printnode-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printnode/openapi/printnode-api-keys-api-openapi.yml
- filename: printnode-clients-api-openapi.yml
  format: yaml
  label: PrintNode Clients API
  slug: printnode-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printnode/openapi/printnode-clients-api-openapi.yml
- filename: printnode-computers-api-openapi.yml
  format: yaml
  label: PrintNode Computers API
  slug: printnode-computers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printnode/openapi/printnode-computers-api-openapi.yml
- filename: printnode-printers-api-openapi.yml
  format: yaml
  label: PrintNode Printers API
  slug: printnode-printers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printnode/openapi/printnode-printers-api-openapi.yml
- filename: printnode-scales-api-openapi.yml
  format: yaml
  label: PrintNode Scales API
  slug: printnode-scales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printnode/openapi/printnode-scales-api-openapi.yml
- filename: printnode-utility-api-openapi.yml
  format: yaml
  label: PrintNode Utility API
  slug: printnode-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printnode/openapi/printnode-utility-api-openapi.yml
- filename: printnode-webhooks-api-openapi.yml
  format: yaml
  label: PrintNode Webhooks API
  slug: printnode-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printnode/openapi/printnode-webhooks-api-openapi.yml
- filename: printnode-print-jobs-api-openapi.yml
  format: yaml
  label: PrintNode Print Jobs API
  slug: printnode-print-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printnode/openapi/printnode-print-jobs-api-openapi.yml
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
  domain: printnode.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  1 14:24:56 2027 GMT
  host: www.printnode.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  1 14:24:56 2027 GMT
  host: api.printnode.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PrintNode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PrintNode, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PrintNode
provider_slug: printnode
slug: printnode-domain-security
source_filename: printnode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.printnode.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 14:24:56 2027 GMT\n  hsts: null\n- host: api.printnode.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 14:24:56 2027 GMT\n  hsts: null\ndomains:\n- domain: printnode.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/printnode/security/printnode-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Printing
- Cloud Printing
- Remote Printing
- Print Jobs
- Hardware
---
