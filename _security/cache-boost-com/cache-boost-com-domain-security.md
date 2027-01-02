---
api_specs:
- filename: cache-boost-com-auth-api-openapi.yml
  format: yaml
  label: CacheBoost Auth API
  slug: cache-boost-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cache-boost-com/openapi/cache-boost-com-auth-api-openapi.yml
- filename: cache-boost-com-boosts-api-openapi.yml
  format: yaml
  label: CacheBoost Boosts API
  slug: cache-boost-com-boosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cache-boost-com/openapi/cache-boost-com-boosts-api-openapi.yml
- filename: cache-boost-com-runs-api-openapi.yml
  format: yaml
  label: CacheBoost Runs API
  slug: cache-boost-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cache-boost-com/openapi/cache-boost-com-runs-api-openapi.yml
- filename: cache-boost-com-sitemaps-api-openapi.yml
  format: yaml
  label: CacheBoost Sitemaps API
  slug: cache-boost-com-sitemaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cache-boost-com/openapi/cache-boost-com-sitemaps-api-openapi.yml
- filename: cache-boost-com-sites-api-openapi.yml
  format: yaml
  label: CacheBoost Sites API
  slug: cache-boost-com-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cache-boost-com/openapi/cache-boost-com-sites-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cache-boost.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 18:17:53 2027 GMT
  host: cache-boost.com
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
- cert_expires: Feb  7 18:17:53 2027 GMT
  host: www.cache-boost.com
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
- cert_expires: Feb  7 18:17:53 2027 GMT
  host: api.cache-boost.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CacheBoost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CacheBoost, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CacheBoost
provider_slug: cache-boost-com
slug: cache-boost-com-domain-security
source_filename: cache-boost-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cache-boost.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 18:17:53 2027 GMT\n  hsts: false\n- host: www.cache-boost.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 18:17:53 2027 GMT\n  hsts: false\n- host: api.cache-boost.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 18:17:53 2027 GMT\n  hsts: null\ndomains:\n- domain: cache-boost.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cache-boost-com/security/cache-boost-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cache
- Performance
- SEO
- WordPress
- CDN
---
