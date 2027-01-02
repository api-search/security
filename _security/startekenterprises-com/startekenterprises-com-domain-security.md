---
api_specs:
- filename: startekenterprises-com-health-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Health API
  slug: startekenterprises-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-health-api-openapi.yml
- filename: startekenterprises-com-keys-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Keys API
  slug: startekenterprises-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-keys-api-openapi.yml
- filename: startekenterprises-com-mcp-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC MCP API
  slug: startekenterprises-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-mcp-api-openapi.yml
- filename: startekenterprises-com-receipts-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Receipts API
  slug: startekenterprises-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-receipts-api-openapi.yml
- filename: startekenterprises-com-refclaim-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Refclaim API
  slug: startekenterprises-com-refclaim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-refclaim-api-openapi.yml
- filename: startekenterprises-com-refcount-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Refcount API
  slug: startekenterprises-com-refcount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-refcount-api-openapi.yml
- filename: startekenterprises-com-refstats-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Refstats API
  slug: startekenterprises-com-refstats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-refstats-api-openapi.yml
- filename: startekenterprises-com-scan-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Scan API
  slug: startekenterprises-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-scan-api-openapi.yml
- filename: startekenterprises-com-sensitivity-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Sensitivity API
  slug: startekenterprises-com-sensitivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-sensitivity-api-openapi.yml
- filename: startekenterprises-com-signup-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Signup API
  slug: startekenterprises-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-signup-api-openapi.yml
- filename: startekenterprises-com-subscribe-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Subscribe API
  slug: startekenterprises-com-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-subscribe-api-openapi.yml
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
  domain: startekenterprises.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 17:05:22 2027 GMT
  host: startekenterprises.com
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
- cert_expires: Mar  9 20:33:29 2027 GMT
  host: agent-shield.startekenterprises.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: StarTek Enterprise Solutions LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StarTek Enterprise Solutions LLC, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: StarTek Enterprise Solutions LLC
provider_slug: startekenterprises-com
slug: startekenterprises-com-domain-security
source_filename: startekenterprises-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: startekenterprises.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 17:05:22 2027 GMT\n  hsts: false\n- host: agent-shield.startekenterprises.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 20:33:29 2027 GMT\n  hsts: null\ndomains:\n- domain: startekenterprises.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/startekenterprises-com/security/startekenterprises-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Security
- Automation
- Enterprise
- Platform
---
