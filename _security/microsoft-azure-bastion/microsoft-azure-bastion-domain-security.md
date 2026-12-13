---
api_specs:
- filename: microsoft-azure-bastion-bastionhosts-api-openapi.yml
  format: yaml
  label: Azure Bastion Bastion Hosts API
  slug: microsoft-azure-bastion-bastionhosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-bastion/openapi/microsoft-azure-bastion-bastionhosts-api-openapi.yml
- filename: microsoft-azure-bastion-bastionshareablelink-api-openapi.yml
  format: yaml
  label: Azure Bastion Bastion Shareable Link API
  slug: microsoft-azure-bastion-bastionshareablelink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-bastion/openapi/microsoft-azure-bastion-bastionshareablelink-api-openapi.yml
- filename: microsoft-azure-bastion-bastion-hosts-api-openapi.yml
  format: yaml
  label: Azure Bastion Bastion Hosts API
  slug: microsoft-azure-bastion-bastion-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-bastion/openapi/microsoft-azure-bastion-bastion-hosts-api-openapi.yml
- filename: microsoft-azure-bastion-operations-api-openapi.yml
  format: yaml
  label: Azure Bastion Operations API
  slug: microsoft-azure-bastion-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-bastion/openapi/microsoft-azure-bastion-operations-api-openapi.yml
description: ''
domains:
- caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: azure.com
  spf: true
- caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dnssec: false
  domain: microsoft.com
  spf: true
hosts:
- cert_expires: Jan  5 19:53:18 2027 GMT
  host: portal.azure.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Dec 11 02:26:09 2026 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Nov  8 23:36:21 2026 GMT
  host: management.azure.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Azure Bastion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Azure Bastion, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Azure Bastion
provider_slug: microsoft-azure-bastion
slug: microsoft-azure-bastion-domain-security
source_filename: microsoft-azure-bastion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portal.azure.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 19:53:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: learn.microsoft.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 11 02:26:09 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: management.azure.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Nov  8 23:36:21 2026 GMT\n  hsts: null\ndomains:\n- domain: azure.com\n  dnssec: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n- domain: microsoft.com\n  dnssec: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-bastion/security/microsoft-azure-bastion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Bastion
- RDP
- Remote Access
- Secure Access
- SSH
---
