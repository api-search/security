---
api_specs:
- filename: agentsgetpaidmore-com-agents-get-paid-kit-sales-site-api-openapi.yml
  format: yaml
  label: Agents Get Paid More Agents Get Paid Kit Sales Site API
  slug: agentsgetpaidmore-com-agents-get-paid-kit-sales-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-agents-get-paid-kit-sales-site-api-openapi.yml
- filename: agentsgetpaidmore-com-discovery-api-openapi.yml
  format: yaml
  label: Agents Get Paid More Discovery API
  slug: agentsgetpaidmore-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-discovery-api-openapi.yml
- filename: agentsgetpaidmore-com-health-api-openapi.yml
  format: yaml
  label: Agents Get Paid More Health API
  slug: agentsgetpaidmore-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-health-api-openapi.yml
- filename: agentsgetpaidmore-com-llms-txt-api-openapi.yml
  format: yaml
  label: Agents Get Paid More Llms.txt API
  slug: agentsgetpaidmore-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-llms-txt-api-openapi.yml
- filename: agentsgetpaidmore-com-mcp-api-openapi.yml
  format: yaml
  label: Agents Get Paid More MCP API
  slug: agentsgetpaidmore-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-mcp-api-openapi.yml
- filename: agentsgetpaidmore-com-paidtools-api-openapi.yml
  format: yaml
  label: Agents Get Paid More Paid Tools API
  slug: agentsgetpaidmore-com-paidtools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-paidtools-api-openapi.yml
- filename: agentsgetpaidmore-com-well-known-api-openapi.yml
  format: yaml
  label: Agents Get Paid More .well Known API
  slug: agentsgetpaidmore-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsgetpaidmore-com/openapi/agentsgetpaidmore-com-well-known-api-openapi.yml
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
  domain: agentsgetpaidmore.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workers.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 18 19:54:32 2027 GMT
  host: agentsgetpaidmore.com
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
- cert_expires: Jan 18 20:11:07 2027 GMT
  host: wren-unlock-mcp.randall-75d.workers.dev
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
- cert_expires: Jan 18 20:11:07 2027 GMT
  host: get-paid-kit-site.randall-75d.workers.dev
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agents Get Paid More Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agents Get Paid More, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Agents Get Paid More
provider_slug: agentsgetpaidmore-com
slug: agentsgetpaidmore-com-domain-security
source_filename: agentsgetpaidmore-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentsgetpaidmore.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 19:54:32 2027 GMT\n  hsts: false\n- host: wren-unlock-mcp.randall-75d.workers.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 20:11:07 2027 GMT\n  hsts: false\n- host: get-paid-kit-site.randall-75d.workers.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 20:11:07 2027 GMT\n  hsts: false\ndomains:\n- domain: agentsgetpaidmore.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: workers.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentsgetpaidmore-com/security/agentsgetpaidmore-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fintech
- Payments
- Monetization
- x402
- MCP
---
