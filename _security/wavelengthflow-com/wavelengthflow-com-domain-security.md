---
api_specs:
- filename: wavelengthflow-com-account-api-openapi.yml
  format: yaml
  label: Wavelength Account API
  slug: wavelengthflow-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-account-api-openapi.yml
- filename: wavelengthflow-com-ai-api-openapi.yml
  format: yaml
  label: Wavelength AI API
  slug: wavelengthflow-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-ai-api-openapi.yml
- filename: wavelengthflow-com-flows-api-openapi.yml
  format: yaml
  label: Wavelength Flows API
  slug: wavelengthflow-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-flows-api-openapi.yml
- filename: wavelengthflow-com-mpp-api-openapi.yml
  format: yaml
  label: Wavelength Mpp API
  slug: wavelengthflow-com-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-mpp-api-openapi.yml
- filename: wavelengthflow-com-organization-api-openapi.yml
  format: yaml
  label: Wavelength Organization API
  slug: wavelengthflow-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-organization-api-openapi.yml
- filename: wavelengthflow-com-sharing-api-openapi.yml
  format: yaml
  label: Wavelength Sharing API
  slug: wavelengthflow-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-sharing-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: wavelengthflow.com
  spf: true
hosts:
- cert_expires: Feb 11 10:22:47 2027 GMT
  host: wavelengthflow.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wavelength Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wavelength, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Wavelength
provider_slug: wavelengthflow-com
slug: wavelengthflow-com-domain-security
source_filename: wavelengthflow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wavelengthflow.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:22:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wavelengthflow.com\n  dnssec: true\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wavelengthflow-com/security/wavelengthflow-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Voice to Diagram
- Process Mapping
- Sales Engineering
- solution architecture
- Integration
- Workflow Automation
---
