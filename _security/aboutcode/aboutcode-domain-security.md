---
api_specs:
- filename: aboutcode-advisories-api-openapi.yml
  format: yaml
  label: AboutCode Advisories API
  slug: aboutcode-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-advisories-api-openapi.yml
- filename: aboutcode-affected-by-advisories-api-openapi.yml
  format: yaml
  label: AboutCode Affected By Advisories API
  slug: aboutcode-affected-by-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-affected-by-advisories-api-openapi.yml
- filename: aboutcode-fixing-advisories-api-openapi.yml
  format: yaml
  label: AboutCode Fixing Advisories API
  slug: aboutcode-fixing-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-fixing-advisories-api-openapi.yml
- filename: aboutcode-from-purl-api-openapi.yml
  format: yaml
  label: AboutCode From Purl API
  slug: aboutcode-from-purl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-from-purl-api-openapi.yml
- filename: aboutcode-package-types-api-openapi.yml
  format: yaml
  label: AboutCode Package Types API
  slug: aboutcode-package-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-package-types-api-openapi.yml
- filename: aboutcode-resources-api-openapi.yml
  format: yaml
  label: AboutCode Resources API
  slug: aboutcode-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-resources-api-openapi.yml
- filename: aboutcode-to-purl-api-openapi.yml
  format: yaml
  label: AboutCode To Purl API
  slug: aboutcode-to-purl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-to-purl-api-openapi.yml
- filename: aboutcode-users-api-openapi.yml
  format: yaml
  label: AboutCode Users API
  slug: aboutcode-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-users-api-openapi.yml
- filename: aboutcode-validate-api-openapi.yml
  format: yaml
  label: AboutCode Validate API
  slug: aboutcode-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-validate-api-openapi.yml
- filename: aboutcode-packages-api-openapi.yml
  format: yaml
  label: AboutCode Packages API
  slug: aboutcode-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutcode/openapi/aboutcode-packages-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: aboutcode.org
  spf: true
hosts:
- cert_expires: Jan  5 21:11:50 2027 GMT
  host: aboutcode.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AboutCode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AboutCode, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AboutCode
provider_slug: aboutcode
slug: aboutcode-domain-security
source_filename: aboutcode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aboutcode.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 21:11:50 2027 GMT\n  hsts: false\ndomains:\n- domain: aboutcode.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aboutcode/security/aboutcode-domain-security.yml
summary_line: TLSv1.3
tags:
- Open Source
- Software Composition Analysis
- Vulnerabilities
- Licenses
- Package URL
- SBOM
- Security
---
