---
api_specs:
- filename: safeline-acl-rules-api-openapi.yml
  format: yaml
  label: SafeLine ACL Rules API
  slug: safeline-acl-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safeline/openapi/safeline-acl-rules-api-openapi.yml
- filename: safeline-authentication-api-openapi.yml
  format: yaml
  label: SafeLine Authentication API
  slug: safeline-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safeline/openapi/safeline-authentication-api-openapi.yml
- filename: safeline-reports-api-openapi.yml
  format: yaml
  label: SafeLine Reports API
  slug: safeline-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safeline/openapi/safeline-reports-api-openapi.yml
- filename: safeline-security-policies-api-openapi.yml
  format: yaml
  label: SafeLine Security Policies API
  slug: safeline-security-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safeline/openapi/safeline-security-policies-api-openapi.yml
- filename: safeline-ssl-certificates-api-openapi.yml
  format: yaml
  label: SafeLine SSL Certificates API
  slug: safeline-ssl-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safeline/openapi/safeline-ssl-certificates-api-openapi.yml
- filename: safeline-system-api-openapi.yml
  format: yaml
  label: SafeLine System API
  slug: safeline-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safeline/openapi/safeline-system-api-openapi.yml
- filename: safeline-users-api-openapi.yml
  format: yaml
  label: SafeLine Users API
  slug: safeline-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safeline/openapi/safeline-users-api-openapi.yml
- filename: safeline-websites-api-openapi.yml
  format: yaml
  label: SafeLine Websites API
  slug: safeline-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safeline/openapi/safeline-websites-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: chaitin.com
  spf: true
hosts:
- cert_expires: Jan 19 09:02:40 2027 GMT
  host: waf.chaitin.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SafeLine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SafeLine, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SafeLine
provider_slug: safeline
slug: safeline-domain-security
source_filename: safeline-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: waf.chaitin.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 09:02:40 2027 GMT\n  hsts: false\ndomains:\n- domain: chaitin.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/safeline/security/safeline-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Proxy
- WAF
- Security
- Open Source
- Reverse Proxy
- API Gateway
---
