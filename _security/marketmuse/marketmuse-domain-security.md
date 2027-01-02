---
api_specs:
- filename: marketmuse-a11ynextgen-api-openapi.yml
  format: yaml
  label: Marketmuse A11 Y Next Gen API
  slug: marketmuse-a11ynextgen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketmuse/openapi/marketmuse-a11ynextgen-api-openapi.yml
- filename: marketmuse-accessibility-api-openapi.yml
  format: yaml
  label: Marketmuse Accessibility API
  slug: marketmuse-accessibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketmuse/openapi/marketmuse-accessibility-api-openapi.yml
- filename: marketmuse-analytics-api-openapi.yml
  format: yaml
  label: Marketmuse Analytics API
  slug: marketmuse-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketmuse/openapi/marketmuse-analytics-api-openapi.yml
- filename: marketmuse-content-api-openapi.yml
  format: yaml
  label: Marketmuse Content API
  slug: marketmuse-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketmuse/openapi/marketmuse-content-api-openapi.yml
- filename: marketmuse-gdpr-api-openapi.yml
  format: yaml
  label: Marketmuse GDPR API
  slug: marketmuse-gdpr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketmuse/openapi/marketmuse-gdpr-api-openapi.yml
- filename: marketmuse-general-api-openapi.yml
  format: yaml
  label: Marketmuse General API
  slug: marketmuse-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketmuse/openapi/marketmuse-general-api-openapi.yml
- filename: marketmuse-integrations-api-openapi.yml
  format: yaml
  label: Marketmuse Integrations API
  slug: marketmuse-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketmuse/openapi/marketmuse-integrations-api-openapi.yml
- filename: marketmuse-policy-api-openapi.yml
  format: yaml
  label: Marketmuse Policy API
  slug: marketmuse-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketmuse/openapi/marketmuse-policy-api-openapi.yml
- filename: marketmuse-quality-assurance-api-openapi.yml
  format: yaml
  label: Marketmuse Quality Assurance API
  slug: marketmuse-quality-assurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketmuse/openapi/marketmuse-quality-assurance-api-openapi.yml
- filename: marketmuse-seo-api-openapi.yml
  format: yaml
  label: Marketmuse SEO API
  slug: marketmuse-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketmuse/openapi/marketmuse-seo-api-openapi.yml
- filename: marketmuse-seov2-api-openapi.yml
  format: yaml
  label: Marketmuse Seo V2 API
  slug: marketmuse-seov2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketmuse/openapi/marketmuse-seov2-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com"
  - 0 issue "geotrust.com"
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: siteimprove.com
  spf: true
hosts:
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: www.siteimprove.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Marketmuse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Marketmuse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Marketmuse
provider_slug: marketmuse
slug: marketmuse-domain-security
source_filename: marketmuse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.siteimprove.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: siteimprove.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"geotrust.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marketmuse/security/marketmuse-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
