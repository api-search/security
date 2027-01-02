---
api_specs:
- filename: invariant-ai-com-air-permits-api-openapi.yml
  format: yaml
  label: Isotach AI Air Permits API
  slug: invariant-ai-com-air-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-air-permits-api-openapi.yml
- filename: invariant-ai-com-cre-api-openapi.yml
  format: yaml
  label: Isotach AI Commercial Real Estate API
  slug: invariant-ai-com-cre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-cre-api-openapi.yml
- filename: invariant-ai-com-data-centers-api-openapi.yml
  format: yaml
  label: Isotach AI Data Centers API
  slug: invariant-ai-com-data-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-data-centers-api-openapi.yml
- filename: invariant-ai-com-geocode-api-openapi.yml
  format: yaml
  label: Isotach AI Geocode API
  slug: invariant-ai-com-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-geocode-api-openapi.yml
- filename: invariant-ai-com-health-api-openapi.yml
  format: yaml
  label: Isotach AI Health API
  slug: invariant-ai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-health-api-openapi.yml
- filename: invariant-ai-com-imagery-api-openapi.yml
  format: yaml
  label: Isotach AI Imagery API
  slug: invariant-ai-com-imagery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-imagery-api-openapi.yml
- filename: invariant-ai-com-keys-api-openapi.yml
  format: yaml
  label: Isotach AI Keys API
  slug: invariant-ai-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-keys-api-openapi.yml
- filename: invariant-ai-com-lookup-api-openapi.yml
  format: yaml
  label: Isotach AI Lookup API
  slug: invariant-ai-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-lookup-api-openapi.yml
- filename: invariant-ai-com-marine-api-openapi.yml
  format: yaml
  label: Isotach AI Marine API
  slug: invariant-ai-com-marine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-marine-api-openapi.yml
- filename: invariant-ai-com-mcp-api-openapi.yml
  format: yaml
  label: Isotach AI MCP API
  slug: invariant-ai-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-mcp-api-openapi.yml
- filename: invariant-ai-com-parcels-api-openapi.yml
  format: yaml
  label: Isotach AI Parcels API
  slug: invariant-ai-com-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-parcels-api-openapi.yml
- filename: invariant-ai-com-permits-api-openapi.yml
  format: yaml
  label: Isotach AI Permits API
  slug: invariant-ai-com-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-permits-api-openapi.yml
- filename: invariant-ai-com-reach-api-openapi.yml
  format: yaml
  label: Isotach AI Reach API
  slug: invariant-ai-com-reach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-reach-api-openapi.yml
- filename: invariant-ai-com-requests-api-openapi.yml
  format: yaml
  label: Isotach AI Requests API
  slug: invariant-ai-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invariant-ai-com/openapi/invariant-ai-com-requests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: isotach.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 09:41:10 2027 GMT
  host: isotach.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 10:48:23 2027 GMT
  host: docs.isotach.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 23:59:59 2027 GMT
  host: api.isotach.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Isotach AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Isotach AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Isotach AI
provider_slug: invariant-ai-com
slug: invariant-ai-com-domain-security
source_filename: invariant-ai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: isotach.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 09:41:10 2027 GMT\n  hsts: false\n- host: docs.isotach.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 10:48:23 2027 GMT\n  hsts: false\n- host: api.isotach.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: isotach.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-21'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/invariant-ai-com/security/invariant-ai-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data
- Geospatial
- Infrastructure
- Real Estate
- Energy
- MCP
---
