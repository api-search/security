---
api_specs:
- filename: nandai-org-billing-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Billing API
  slug: nandai-org-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-billing-api-openapi.yml
- filename: nandai-org-discovery-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Discovery API
  slug: nandai-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-discovery-api-openapi.yml
- filename: nandai-org-health-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Health API
  slug: nandai-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-health-api-openapi.yml
- filename: nandai-org-markets-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Markets API
  slug: nandai-org-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-markets-api-openapi.yml
- filename: nandai-org-mcp-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) MCP API
  slug: nandai-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-mcp-api-openapi.yml
- filename: nandai-org-seo-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) SEO API
  slug: nandai-org-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-seo-api-openapi.yml
- filename: nandai-org-studio-api-openapi.yml
  format: yaml
  label: Nandai Jewels (Destiny) Studio API
  slug: nandai-org-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nandai-org/openapi/nandai-org-studio-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nandai.org
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 04:07:36 2027 GMT
  host: nandai.org
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 21 03:56:12 2027 GMT
  host: docs.nandai.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nandai AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nandai AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nandai AI
provider_slug: nandai-org
slug: nandai-org-domain-security
source_filename: nandai-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nandai.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 04:07:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.nandai.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 03:56:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nandai.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nandai-org/security/nandai-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Studios
- PDF Tools
- CAD
- SEO
- Financial-Tools
- Post-Quantum Security
- Market Data
- Citation Verification
- MCP
---
