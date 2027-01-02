---
api_specs:
- filename: docverdict-com-analyze-api-openapi.yml
  format: yaml
  label: DocVerdict Analyze API
  slug: docverdict-com-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docverdict-com/openapi/docverdict-com-analyze-api-openapi.yml
- filename: docverdict-com-api-access-api-openapi.yml
  format: yaml
  label: DocVerdict Api Access API
  slug: docverdict-com-api-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docverdict-com/openapi/docverdict-com-api-access-api-openapi.yml
- filename: docverdict-com-artifacts-api-openapi.yml
  format: yaml
  label: DocVerdict Artifacts API
  slug: docverdict-com-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docverdict-com/openapi/docverdict-com-artifacts-api-openapi.yml
- filename: docverdict-com-checkout-api-openapi.yml
  format: yaml
  label: DocVerdict Checkout API
  slug: docverdict-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docverdict-com/openapi/docverdict-com-checkout-api-openapi.yml
- filename: docverdict-com-health-api-openapi.yml
  format: yaml
  label: DocVerdict Health API
  slug: docverdict-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docverdict-com/openapi/docverdict-com-health-api-openapi.yml
- filename: docverdict-com-license-api-openapi.yml
  format: yaml
  label: DocVerdict License API
  slug: docverdict-com-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docverdict-com/openapi/docverdict-com-license-api-openapi.yml
- filename: docverdict-com-mcp-api-openapi.yml
  format: yaml
  label: DocVerdict MCP API
  slug: docverdict-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docverdict-com/openapi/docverdict-com-mcp-api-openapi.yml
- filename: docverdict-com-pro-api-openapi.yml
  format: yaml
  label: DocVerdict Pro API
  slug: docverdict-com-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docverdict-com/openapi/docverdict-com-pro-api-openapi.yml
- filename: docverdict-com-report-api-openapi.yml
  format: yaml
  label: DocVerdict Report API
  slug: docverdict-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docverdict-com/openapi/docverdict-com-report-api-openapi.yml
- filename: docverdict-com-stripe-api-openapi.yml
  format: yaml
  label: DocVerdict Stripe API
  slug: docverdict-com-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docverdict-com/openapi/docverdict-com-stripe-api-openapi.yml
- filename: docverdict-com-well-known-api-openapi.yml
  format: yaml
  label: DocVerdict .well Known API
  slug: docverdict-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docverdict-com/openapi/docverdict-com-well-known-api-openapi.yml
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
  domain: docverdict.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 00:21:19 2027 GMT
  host: docverdict.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 11:52:11 2027 GMT
  host: api.docverdict.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DocVerdict Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DocVerdict, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: DocVerdict
provider_slug: docverdict-com
slug: docverdict-com-domain-security
source_filename: docverdict-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docverdict.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 00:21:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.docverdict.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 11:52:11 2027 GMT\n  hsts: null\ndomains:\n- domain: docverdict.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docverdict-com/security/docverdict-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Documents
- Forensics
- PDF
- Metadata
- Verification
- Free
---
