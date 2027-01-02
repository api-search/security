---
api_specs:
- filename: php-fpm-ping-api-openapi.yml
  format: yaml
  label: PHP-FPM Ping API
  slug: php-fpm-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/php-fpm/openapi/php-fpm-ping-api-openapi.yml
- filename: php-fpm-status-api-openapi.yml
  format: yaml
  label: PHP-FPM Status API
  slug: php-fpm-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/php-fpm/openapi/php-fpm-status-api-openapi.yml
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
  domain: php.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 09:33:35 2027 GMT
  host: www.php.net
  hsts: true
  hsts_max_age: 15768000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PHP-FPM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PHP-FPM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PHP-FPM
provider_slug: php-fpm
slug: php-fpm-domain-security
source_filename: php-fpm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.php.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 09:33:35 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: php.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/php-fpm/security/php-fpm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PHP
- FastCGI
- Process-Manager
- Web Server
- Application Server
- Open Source
---
