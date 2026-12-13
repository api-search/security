---
api_specs:
- filename: microsoft-package-packagecontent-api-openapi.yml
  format: yaml
  label: Microsoft Package PackageContent API
  slug: microsoft-package-packagecontent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-package/openapi/microsoft-package-packagecontent-api-openapi.yml
- filename: microsoft-package-registration-api-openapi.yml
  format: yaml
  label: Microsoft Package Registration API
  slug: microsoft-package-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-package/openapi/microsoft-package-registration-api-openapi.yml
- filename: microsoft-package-search-api-openapi.yml
  format: yaml
  label: Microsoft Package Search API
  slug: microsoft-package-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-package/openapi/microsoft-package-search-api-openapi.yml
- filename: microsoft-package-service-index-api-openapi.yml
  format: yaml
  label: Microsoft Package Service Index API
  slug: microsoft-package-service-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-package/openapi/microsoft-package-service-index-api-openapi.yml
description: ''
domains:
- caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dnssec: false
  domain: microsoft.com
  spf: true
- caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dnssec: false
  domain: nuget.org
  spf: true
hosts:
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May  7 19:07:52 2027 GMT
  host: developer.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 19 12:04:14 2027 GMT
  host: www.nuget.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microsoft Package Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Package, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Package
provider_slug: microsoft-package
slug: microsoft-package-domain-security
source_filename: microsoft-package-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: developer.microsoft.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 19:07:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.nuget.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 12:04:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n- domain: nuget.org\n  dnssec: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
source_yaml_url: https://artifacts.apis.io/microsoft-package/security/microsoft-package-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Azure Artifacts
- Developer Tools
- Microsoft
- NuGet
- Package Management
- Win Get
---
