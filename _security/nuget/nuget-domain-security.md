---
api_specs:
- filename: nuget-package-publish-api-openapi.yml
  format: yaml
  label: NuGet Package Publish API
  slug: nuget-package-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-package-publish-api-openapi.yml
- filename: nuget-registration-api-openapi.yml
  format: yaml
  label: NuGet Registration API
  slug: nuget-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-registration-api-openapi.yml
- filename: nuget-service-index-api-openapi.yml
  format: yaml
  label: NuGet Service Index API
  slug: nuget-service-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-service-index-api-openapi.yml
- filename: nuget-autocomplete-api-openapi.yml
  format: yaml
  label: Microsoft NuGet Autocomplete API
  slug: microsoft-nuget-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-autocomplete-api-openapi.yml
- filename: nuget-flatcontainer-api-openapi.yml
  format: yaml
  label: Microsoft NuGet Flatcontainer API
  slug: microsoft-nuget-flatcontainer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-flatcontainer-api-openapi.yml
- filename: nuget-query-api-openapi.yml
  format: yaml
  label: Microsoft NuGet Query API
  slug: microsoft-nuget-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-query-api-openapi.yml
- filename: nuget-registration5-gz-semver2-api-openapi.yml
  format: yaml
  label: Microsoft NuGet Registration5 Gz Semver2 API
  slug: microsoft-nuget-registration5-gz-semver2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuget/openapi/nuget-registration5-gz-semver2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nuget.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 11:23:11 2027 GMT
  host: www.nuget.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 11:23:11 2027 GMT
  host: api.nuget.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NuGet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NuGet, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NuGet
provider_slug: nuget
slug: nuget-domain-security
source_filename: nuget-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.nuget.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:23:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nuget.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:23:11 2027 GMT\n  hsts: null\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n\
  \  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nuget.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nuget/security/nuget-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Package Management
- .NET
- Packages
- Dependencies
- Software Distribution
- Registry
- Developer Tools
---
