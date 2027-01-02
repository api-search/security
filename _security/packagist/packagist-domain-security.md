---
api_specs:
- filename: packagist-metadata-api-openapi.yml
  format: yaml
  label: Packagist Metadata API
  slug: packagist-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packagist/openapi/packagist-metadata-api-openapi.yml
- filename: packagist-packages-api-openapi.yml
  format: yaml
  label: Packagist Packages API
  slug: packagist-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packagist/openapi/packagist-packages-api-openapi.yml
- filename: packagist-search-api-openapi.yml
  format: yaml
  label: Packagist Search API
  slug: packagist-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packagist/openapi/packagist-search-api-openapi.yml
- filename: packagist-security-api-openapi.yml
  format: yaml
  label: Packagist Security API
  slug: packagist-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packagist/openapi/packagist-security-api-openapi.yml
- filename: packagist-statistics-api-openapi.yml
  format: yaml
  label: Packagist Statistics API
  slug: packagist-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packagist/openapi/packagist-statistics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@packagist.org"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: packagist.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 18:11:12 2027 GMT
  host: packagist.org
  hsts: true
  hsts_max_age: 31104000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 17:34:44 2027 GMT
  host: repo.packagist.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Packagist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Packagist, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Packagist
provider_slug: packagist
slug: packagist-domain-security
source_filename: packagist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: packagist.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 18:11:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31104000\n- host: repo.packagist.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 17:34:44 2027 GMT\n  hsts: false\ndomains:\n- domain: packagist.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@packagist.org\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/packagist/security/packagist-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Composer
- PHP
- Package Registry
- Dependency Management
- Open Source
- Developer Tools
- Software Supply Chain
- Security Advisories
---
