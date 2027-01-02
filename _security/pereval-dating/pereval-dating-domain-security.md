---
api_specs:
- filename: pereval-dating-capabilities-api-openapi.yml
  format: yaml
  label: Pereval Dating API Capabilities API
  slug: pereval-dating-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-capabilities-api-openapi.yml
- filename: pereval-dating-commerce-api-openapi.yml
  format: yaml
  label: Pereval Dating API Commerce API
  slug: pereval-dating-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-commerce-api-openapi.yml
- filename: pereval-dating-events-api-openapi.yml
  format: yaml
  label: Pereval Dating API Events API
  slug: pereval-dating-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-events-api-openapi.yml
- filename: pereval-dating-feed-api-openapi.yml
  format: yaml
  label: Pereval Dating API Feed API
  slug: pereval-dating-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-feed-api-openapi.yml
- filename: pereval-dating-healthz-api-openapi.yml
  format: yaml
  label: Pereval Dating API Healthz API
  slug: pereval-dating-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-healthz-api-openapi.yml
- filename: pereval-dating-integration-api-openapi.yml
  format: yaml
  label: Pereval Dating API Integration API
  slug: pereval-dating-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-integration-api-openapi.yml
- filename: pereval-dating-languages-api-openapi.yml
  format: yaml
  label: Pereval Dating API Languages API
  slug: pereval-dating-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-languages-api-openapi.yml
- filename: pereval-dating-likes-matches-api-openapi.yml
  format: yaml
  label: Pereval Dating API Likes & matches API
  slug: pereval-dating-likes-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-likes-matches-api-openapi.yml
- filename: pereval-dating-mcp-api-openapi.yml
  format: yaml
  label: Pereval Dating API MCP API
  slug: pereval-dating-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-mcp-api-openapi.yml
- filename: pereval-dating-members-api-openapi.yml
  format: yaml
  label: Pereval Dating API Members API
  slug: pereval-dating-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-members-api-openapi.yml
- filename: pereval-dating-messages-api-openapi.yml
  format: yaml
  label: Pereval Dating API Messages API
  slug: pereval-dating-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-messages-api-openapi.yml
- filename: pereval-dating-photo-check-api-openapi.yml
  format: yaml
  label: Pereval Dating API Photo check API
  slug: pereval-dating-photo-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-photo-check-api-openapi.yml
- filename: pereval-dating-readyz-api-openapi.yml
  format: yaml
  label: Pereval Dating API Readyz API
  slug: pereval-dating-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-readyz-api-openapi.yml
- filename: pereval-dating-safety-api-openapi.yml
  format: yaml
  label: Pereval Dating API Safety API
  slug: pereval-dating-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pereval-dating/openapi/pereval-dating-safety-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pereval.dating
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 22:41:31 2027 GMT
  host: pereval.dating
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 22:41:31 2027 GMT
  host: api.pereval.dating
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pereval Dating API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pereval Dating API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Pereval Dating API
provider_slug: pereval-dating
slug: pereval-dating-domain-security
source_filename: pereval-dating-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pereval.dating\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 22:41:31 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.pereval.dating\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 22:41:31 2027 GMT\n  hsts: null\ndomains:\n- domain: pereval.dating\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pereval-dating/security/pereval-dating-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Dating
- Cross-Platform
- Integration
- Networks
---
