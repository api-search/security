---
api_specs:
- filename: pkgseek-com-agent-api-openapi.yml
  format: yaml
  label: PkgSeek Agent API
  slug: pkgseek-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-agent-api-openapi.yml
- filename: pkgseek-com-elf-api-openapi.yml
  format: yaml
  label: PkgSeek Elf API
  slug: pkgseek-com-elf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-elf-api-openapi.yml
- filename: pkgseek-com-files-api-openapi.yml
  format: yaml
  label: PkgSeek Files API
  slug: pkgseek-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-files-api-openapi.yml
- filename: pkgseek-com-install-api-openapi.yml
  format: yaml
  label: PkgSeek Install API
  slug: pkgseek-com-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-install-api-openapi.yml
- filename: pkgseek-com-management-api-openapi.yml
  format: yaml
  label: PkgSeek Management API
  slug: pkgseek-com-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-management-api-openapi.yml
- filename: pkgseek-com-meta-api-openapi.yml
  format: yaml
  label: PkgSeek Meta API
  slug: pkgseek-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-meta-api-openapi.yml
- filename: pkgseek-com-migration-api-openapi.yml
  format: yaml
  label: PkgSeek Migration API
  slug: pkgseek-com-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-migration-api-openapi.yml
- filename: pkgseek-com-openwrt-api-openapi.yml
  format: yaml
  label: PkgSeek Openwrt API
  slug: pkgseek-com-openwrt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-openwrt-api-openapi.yml
- filename: pkgseek-com-packages-api-openapi.yml
  format: yaml
  label: PkgSeek Packages API
  slug: pkgseek-com-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-packages-api-openapi.yml
- filename: pkgseek-com-reports-api-openapi.yml
  format: yaml
  label: PkgSeek Reports API
  slug: pkgseek-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-reports-api-openapi.yml
- filename: pkgseek-com-search-api-openapi.yml
  format: yaml
  label: PkgSeek Search API
  slug: pkgseek-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-search-api-openapi.yml
- filename: pkgseek-com-security-api-openapi.yml
  format: yaml
  label: PkgSeek Security API
  slug: pkgseek-com-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-security-api-openapi.yml
- filename: pkgseek-com-tools-api-openapi.yml
  format: yaml
  label: PkgSeek Tools API
  slug: pkgseek-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pkgseek-com/openapi/pkgseek-com-tools-api-openapi.yml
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
  domain: pkgseek.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Jan 27 11:03:39 2027 GMT
  host: pkgseek.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PkgSeek Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PkgSeek, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PkgSeek
provider_slug: pkgseek-com
slug: pkgseek-com-domain-security
source_filename: pkgseek-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pkgseek.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:03:39 2027 GMT\n  hsts: false\ndomains:\n- domain: pkgseek.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pkgseek-com/security/pkgseek-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Package
- Search
- Open Source
- Linux
- DevOps
---
