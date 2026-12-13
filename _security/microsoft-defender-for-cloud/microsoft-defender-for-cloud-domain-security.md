---
api_specs:
- filename: microsoft-defender-for-cloud-datascanners-api-openapi.yml
  format: yaml
  label: Microsoft Defender for Cloud Data Scanners API
  slug: microsoft-defender-for-cloud-datascanners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-defender-for-cloud/openapi/microsoft-defender-for-cloud-datascanners-api-openapi.yml
- filename: microsoft-defender-for-cloud-alerts-api-openapi.yml
  format: yaml
  label: Microsoft Defender for Cloud Alerts API
  slug: microsoft-defender-for-cloud-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-defender-for-cloud/openapi/microsoft-defender-for-cloud-alerts-api-openapi.yml
- filename: microsoft-defender-for-cloud-assessments-api-openapi.yml
  format: yaml
  label: Microsoft Defender for Cloud Assessments API
  slug: microsoft-defender-for-cloud-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-defender-for-cloud/openapi/microsoft-defender-for-cloud-assessments-api-openapi.yml
- filename: microsoft-defender-for-cloud-pricings-api-openapi.yml
  format: yaml
  label: Microsoft Defender for Cloud Pricings API
  slug: microsoft-defender-for-cloud-pricings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-defender-for-cloud/openapi/microsoft-defender-for-cloud-pricings-api-openapi.yml
- filename: microsoft-defender-for-cloud-securescores-api-openapi.yml
  format: yaml
  label: Microsoft Defender for Cloud Secure Scores API
  slug: microsoft-defender-for-cloud-securescores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-defender-for-cloud/openapi/microsoft-defender-for-cloud-securescores-api-openapi.yml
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
  domain: azure.com
  spf: true
hosts:
- cert_expires: Apr  2 19:05:38 2027 GMT
  host: azure.microsoft.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 21 09:41:22 2027 GMT
  host: management.azure.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microsoft Defender for Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Defender for Cloud, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Defender for Cloud
provider_slug: microsoft-defender-for-cloud
slug: microsoft-defender-for-cloud-domain-security
source_filename: microsoft-defender-for-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: azure.microsoft.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 19:05:38 2027 GMT\n  hsts: null\n- host: learn.microsoft.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: management.azure.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 09:41:22 2027 GMT\n  hsts: null\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n- domain: azure.com\n  dnssec: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
source_yaml_url: https://artifacts.apis.io/microsoft-defender-for-cloud/security/microsoft-defender-for-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Security
- CSPM
- CWPP
- CNAPP
- Threat Protection
- Compliance
- Vulnerability Management
- Microsoft Azure
---
