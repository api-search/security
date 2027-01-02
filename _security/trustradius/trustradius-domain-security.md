---
api_specs:
- filename: trustradius-product-data-api-openapi.yml
  format: yaml
  label: TrustRadius Product Data API
  slug: trustradius-product-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustradius/openapi/trustradius-product-data-api-openapi.yml
- filename: trustradius-intent-data-api-openapi.yml
  format: yaml
  label: TrustRadius Downstream Intent Data API
  slug: trustradius-intent-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustradius/openapi/trustradius-intent-data-api-openapi.yml
- filename: trustradius-trustquotes-api-openapi.yml
  format: yaml
  label: TrustRadius TrustQuotes Content Syndication API
  slug: trustradius-trustquotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustradius/openapi/trustradius-trustquotes-api-openapi.yml
- filename: trustradius-traffic-data-api-openapi.yml
  format: yaml
  label: TrustRadius Traffic Data API
  slug: trustradius-traffic-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustradius/openapi/trustradius-traffic-data-api-openapi.yml
- filename: trustradius-legacy-api-openapi.yml
  format: yaml
  label: TrustRadius Legacy Visitor Insights API
  slug: trustradius-legacy-visitor-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustradius/openapi/trustradius-legacy-api-openapi.yml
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
  domain: trustradius.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 11:52:06 2027 GMT
  host: www.trustradius.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 02:08:01 2027 GMT
  host: solutions.trustradius.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 15 02:01:10 2027 GMT
  host: apidocs.trustradius.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TrustRadius Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrustRadius, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TrustRadius
provider_slug: trustradius
slug: trustradius-domain-security
source_filename: trustradius-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trustradius.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 11:52:06 2027 GMT\n  hsts: null\n- host: solutions.trustradius.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 02:08:01 2027 GMT\n  hsts: false\n- host: apidocs.trustradius.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 02:01:10 2027 GMT\n  hsts: null\ndomains:\n- domain: trustradius.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trustradius/security/trustradius-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- B2B Software Reviews
- Buyer Intelligence
- Intent Data
- Software Reviews
- Reviews
- Product Reviews
- Content Syndication
- Account Based Marketing
- Marketing
- Analytics
---
