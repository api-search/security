---
api_specs:
- filename: emile-wine-api-keys-api-openapi.yml
  format: yaml
  label: Émile API Keys API
  slug: emile-wine-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-api-keys-api-openapi.yml
- filename: emile-wine-auth-api-openapi.yml
  format: yaml
  label: Émile Auth API
  slug: emile-wine-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-auth-api-openapi.yml
- filename: emile-wine-blog-internal-api-openapi.yml
  format: yaml
  label: Émile Blog internal API
  slug: emile-wine-blog-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-blog-internal-api-openapi.yml
- filename: emile-wine-bottles-api-openapi.yml
  format: yaml
  label: Émile Bottles API
  slug: emile-wine-bottles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-bottles-api-openapi.yml
- filename: emile-wine-cellars-api-openapi.yml
  format: yaml
  label: Émile Cellars API
  slug: emile-wine-cellars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-cellars-api-openapi.yml
- filename: emile-wine-dashboard-internal-api-openapi.yml
  format: yaml
  label: Émile Dashboard internal API
  slug: emile-wine-dashboard-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-dashboard-internal-api-openapi.yml
- filename: emile-wine-health-api-openapi.yml
  format: yaml
  label: Émile Health API
  slug: emile-wine-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-health-api-openapi.yml
- filename: emile-wine-legal-api-openapi.yml
  format: yaml
  label: Émile Legal API
  slug: emile-wine-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-legal-api-openapi.yml
- filename: emile-wine-oauth-api-openapi.yml
  format: yaml
  label: Émile OAuth API
  slug: emile-wine-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-oauth-api-openapi.yml
- filename: emile-wine-profile-api-openapi.yml
  format: yaml
  label: Émile Profile API
  slug: emile-wine-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-profile-api-openapi.yml
- filename: emile-wine-rag-api-openapi.yml
  format: yaml
  label: Émile RAG API
  slug: emile-wine-rag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-rag-api-openapi.yml
- filename: emile-wine-rag-internal-api-openapi.yml
  format: yaml
  label: Émile RAG internal API
  slug: emile-wine-rag-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-rag-internal-api-openapi.yml
- filename: emile-wine-recommendations-api-openapi.yml
  format: yaml
  label: Émile Recommendations API
  slug: emile-wine-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-recommendations-api-openapi.yml
- filename: emile-wine-scan-api-openapi.yml
  format: yaml
  label: Émile Scan API
  slug: emile-wine-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-scan-api-openapi.yml
- filename: emile-wine-wines-api-openapi.yml
  format: yaml
  label: Émile Wines API
  slug: emile-wine-wines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emile-wine/openapi/emile-wine-wines-api-openapi.yml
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
  domain: emile.wine
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 21:06:40 2027 GMT
  host: emile.wine
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 21:06:25 2027 GMT
  host: api.emile.wine
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Émile Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Émile, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Émile
provider_slug: emile-wine
slug: emile-wine-domain-security
source_filename: emile-wine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emile.wine\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 21:06:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.emile.wine\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 21:06:25 2027 GMT\n  hsts: null\ndomains:\n- domain: emile.wine\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emile-wine/security/emile-wine-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Wine
- iOS
- Artificial Intelligence
- Privacy
- French
---
