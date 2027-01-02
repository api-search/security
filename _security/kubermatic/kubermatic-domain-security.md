---
api_specs:
- filename: kubermatic-apis-api-openapi.yml
  format: yaml
  label: Kubermatic APIs API
  slug: kubermatic-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubermatic/openapi/kubermatic-apis-api-openapi.yml
- filename: kubermatic-auth-api-openapi.yml
  format: yaml
  label: Kubermatic Auth API
  slug: kubermatic-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubermatic/openapi/kubermatic-auth-api-openapi.yml
- filename: kubermatic-clusters-api-openapi.yml
  format: yaml
  label: Kubermatic Clusters API
  slug: kubermatic-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubermatic/openapi/kubermatic-clusters-api-openapi.yml
- filename: kubermatic-healthz-api-openapi.yml
  format: yaml
  label: Kubermatic Healthz API
  slug: kubermatic-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubermatic/openapi/kubermatic-healthz-api-openapi.yml
- filename: kubermatic-kubermatic-api-api-openapi.yml
  format: yaml
  label: Kubermatic Kubermatic API
  slug: kubermatic-kubermatic-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubermatic/openapi/kubermatic-kubermatic-api-api-openapi.yml
- filename: kubermatic-kubermatic-api-openapi.yml
  format: yaml
  label: Kubermatic Kubermatic API
  slug: kubermatic-kubermatic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubermatic/openapi/kubermatic-kubermatic-api-openapi.yml
- filename: kubermatic-mcp-api-openapi.yml
  format: yaml
  label: Kubermatic MCP API
  slug: kubermatic-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubermatic/openapi/kubermatic-mcp-api-openapi.yml
- filename: kubermatic-metrics-api-openapi.yml
  format: yaml
  label: Kubermatic Metrics API
  slug: kubermatic-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubermatic/openapi/kubermatic-metrics-api-openapi.yml
- filename: kubermatic-well-known-api-openapi.yml
  format: yaml
  label: Kubermatic .well Known API
  slug: kubermatic-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubermatic/openapi/kubermatic-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kubermatic.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - docusign
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 19 01:26:27 2027 GMT
  host: www.kubermatic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 14:43:58 2027 GMT
  host: docs.kubermatic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kubermatic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kubermatic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kubermatic
provider_slug: kubermatic
slug: kubermatic-domain-security
source_filename: kubermatic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kubermatic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 01:26:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.kubermatic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 14:43:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kubermatic.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - docusign\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n  \
  \  published: false\n"
source_yaml_url: https://artifacts.apis.io/kubermatic/security/kubermatic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Kubernetes
- Multi-Cloud
- Platform
- Artificial Intelligence
---
