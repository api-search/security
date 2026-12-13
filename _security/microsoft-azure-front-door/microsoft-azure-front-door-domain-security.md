---
api_specs:
- filename: microsoft-azure-front-door-checkfrontdoornameavailability-api-openapi.yml
  format: yaml
  label: Azure Front Door Check Front Door Name Availability API
  slug: microsoft-azure-front-door-checkfrontdoornameavailability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-checkfrontdoornameavailability-api-openapi.yml
- filename: microsoft-azure-front-door-checkfrontdoornameavailabilitywithsubscription-api-openapi.yml
  format: yaml
  label: Azure Front Door Check Front Door Name Availability With Subscription API
  slug: microsoft-azure-front-door-checkfrontdoornameavailabilitywithsubscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-checkfrontdoornameavailabilitywithsubscription-api-openapi.yml
- filename: microsoft-azure-front-door-experiments-api-openapi.yml
  format: yaml
  label: Azure Front Door Experiments API
  slug: microsoft-azure-front-door-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-experiments-api-openapi.yml
- filename: microsoft-azure-front-door-frontdoors-api-openapi.yml
  format: yaml
  label: Azure Front Door Front Doors API
  slug: microsoft-azure-front-door-frontdoors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-frontdoors-api-openapi.yml
- filename: microsoft-azure-front-door-networkexperimentprofiles-api-openapi.yml
  format: yaml
  label: Azure Front Door Network Experiment Profiles API
  slug: microsoft-azure-front-door-networkexperimentprofiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-networkexperimentprofiles-api-openapi.yml
- filename: microsoft-azure-front-door-preconfiguredendpoints-api-openapi.yml
  format: yaml
  label: Azure Front Door Preconfigured Endpoints API
  slug: microsoft-azure-front-door-preconfiguredendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-preconfiguredendpoints-api-openapi.yml
- filename: microsoft-azure-front-door-reports-api-openapi.yml
  format: yaml
  label: Azure Front Door Reports API
  slug: microsoft-azure-front-door-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-reports-api-openapi.yml
- filename: microsoft-azure-front-door-webapplicationfirewallmanagedrulesets-api-openapi.yml
  format: yaml
  label: Azure Front Door Web Application Firewall Managed Rule Sets API
  slug: microsoft-azure-front-door-webapplicationfirewallmanagedrulesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-webapplicationfirewallmanagedrulesets-api-openapi.yml
- filename: microsoft-azure-front-door-webapplicationfirewallpolicies-api-openapi.yml
  format: yaml
  label: Azure Front Door Web Application Firewall Policies API
  slug: microsoft-azure-front-door-webapplicationfirewallpolicies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-webapplicationfirewallpolicies-api-openapi.yml
- filename: microsoft-azure-front-door-operations-api-openapi.yml
  format: yaml
  label: Azure Front Door Operations API
  slug: microsoft-azure-front-door-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-operations-api-openapi.yml
- filename: microsoft-azure-front-door-profiles-api-openapi.yml
  format: yaml
  label: Azure Front Door Profiles API
  slug: microsoft-azure-front-door-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-profiles-api-openapi.yml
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
name: Azure Front Door Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Azure Front Door, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Azure Front Door
provider_slug: microsoft-azure-front-door
slug: microsoft-azure-front-door-domain-security
source_filename: microsoft-azure-front-door-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portal.azure.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 19:53:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: learn.microsoft.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 11 02:26:09 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: management.azure.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Nov  8 23:36:21 2026 GMT\n  hsts: null\ndomains:\n- domain: azure.com\n  dnssec: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n- domain: microsoft.com\n  dnssec: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-front-door/security/microsoft-azure-front-door-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CDN
- Edge
- Global Routing
- Load Balancing
- WAF
---
