---
api_specs:
- filename: n9t2-com-agent-api-openapi.yml
  format: yaml
  label: N9T2 Agent API
  slug: n9t2-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n9t2-com/openapi/n9t2-com-agent-api-openapi.yml
- filename: n9t2-com-bridge-api-openapi.yml
  format: yaml
  label: N9T2 Bridge API
  slug: n9t2-com-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n9t2-com/openapi/n9t2-com-bridge-api-openapi.yml
- filename: n9t2-com-gateway-api-openapi.yml
  format: yaml
  label: N9T2 Gateway API
  slug: n9t2-com-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n9t2-com/openapi/n9t2-com-gateway-api-openapi.yml
- filename: n9t2-com-health-api-openapi.yml
  format: yaml
  label: N9T2 Health API
  slug: n9t2-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n9t2-com/openapi/n9t2-com-health-api-openapi.yml
- filename: n9t2-com-pricing-api-openapi.yml
  format: yaml
  label: N9T2 Pricing API
  slug: n9t2-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n9t2-com/openapi/n9t2-com-pricing-api-openapi.yml
- filename: n9t2-com-stats-api-openapi.yml
  format: yaml
  label: N9T2 Stats API
  slug: n9t2-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/n9t2-com/openapi/n9t2-com-stats-api-openapi.yml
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
  domain: n9t2.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 17:19:48 2027 GMT
  host: n9t2.com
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
- cert_expires: Feb 16 17:19:48 2027 GMT
  host: x402.n9t2.com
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
name: N9T2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for N9T2, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: N9T2
provider_slug: n9t2-com
slug: n9t2-com-domain-security
source_filename: n9t2-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: n9t2.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 17:19:48 2027 GMT\n  hsts: null\n- host: x402.n9t2.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 17:19:48 2027 GMT\n  hsts: null\ndomains:\n- domain: n9t2.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/n9t2-com/security/n9t2-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Music
- Blockchain
- Creator Economy
- XRP
- Decentralized Finance
---
