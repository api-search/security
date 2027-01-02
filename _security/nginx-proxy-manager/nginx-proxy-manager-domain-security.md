---
api_specs:
- filename: nginx-proxy-manager-audit-log-api-openapi.yml
  format: yaml
  label: Nginx Proxy Manager Audit Log API
  slug: nginx-proxy-manager-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nginx-proxy-manager/openapi/nginx-proxy-manager-audit-log-api-openapi.yml
- filename: nginx-proxy-manager-logs-api-openapi.yml
  format: yaml
  label: Nginx Proxy Manager Logs API
  slug: nginx-proxy-manager-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nginx-proxy-manager/openapi/nginx-proxy-manager-logs-api-openapi.yml
- filename: nginx-proxy-manager-nginx-api-openapi.yml
  format: yaml
  label: Nginx Proxy Manager Nginx API
  slug: nginx-proxy-manager-nginx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nginx-proxy-manager/openapi/nginx-proxy-manager-nginx-api-openapi.yml
- filename: nginx-proxy-manager-nginx-proxy-manager-api-api-openapi.yml
  format: yaml
  label: Nginx Proxy Manager Nginx Proxy Manager API
  slug: nginx-proxy-manager-nginx-proxy-manager-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nginx-proxy-manager/openapi/nginx-proxy-manager-nginx-proxy-manager-api-api-openapi.yml
- filename: nginx-proxy-manager-reports-api-openapi.yml
  format: yaml
  label: Nginx Proxy Manager Reports API
  slug: nginx-proxy-manager-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nginx-proxy-manager/openapi/nginx-proxy-manager-reports-api-openapi.yml
- filename: nginx-proxy-manager-schema-api-openapi.yml
  format: yaml
  label: Nginx Proxy Manager Schema API
  slug: nginx-proxy-manager-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nginx-proxy-manager/openapi/nginx-proxy-manager-schema-api-openapi.yml
- filename: nginx-proxy-manager-settings-api-openapi.yml
  format: yaml
  label: Nginx Proxy Manager Settings API
  slug: nginx-proxy-manager-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nginx-proxy-manager/openapi/nginx-proxy-manager-settings-api-openapi.yml
- filename: nginx-proxy-manager-tokens-api-openapi.yml
  format: yaml
  label: Nginx Proxy Manager Tokens API
  slug: nginx-proxy-manager-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nginx-proxy-manager/openapi/nginx-proxy-manager-tokens-api-openapi.yml
- filename: nginx-proxy-manager-users-api-openapi.yml
  format: yaml
  label: Nginx Proxy Manager Users API
  slug: nginx-proxy-manager-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nginx-proxy-manager/openapi/nginx-proxy-manager-users-api-openapi.yml
- filename: nginx-proxy-manager-version-api-openapi.yml
  format: yaml
  label: Nginx Proxy Manager Version API
  slug: nginx-proxy-manager-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nginx-proxy-manager/openapi/nginx-proxy-manager-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nginxproxymanager.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 23:08:59 2027 GMT
  host: nginxproxymanager.com
  hsts: true
  hsts_max_age: 15552000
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
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nginx Proxy Manager Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nginx Proxy Manager, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nginx Proxy Manager
provider_slug: nginx-proxy-manager
slug: nginx-proxy-manager-domain-security
source_filename: nginx-proxy-manager-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nginxproxymanager.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:08:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: nginxproxymanager.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nginx-proxy-manager/security/nginx-proxy-manager-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Open Source
- Docker
- NGINX
- Proxy
- SSL
---
