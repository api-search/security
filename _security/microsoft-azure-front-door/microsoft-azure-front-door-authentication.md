---
anonymous_access: false
api_key_in: []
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
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Azure Front Door Authentication
name_suffix: Authentication
oauth_flows:
- implicit
overview: Azure Front Door secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the implicit flow(s).
provider_name: Azure Front Door
provider_slug: microsoft-azure-front-door
scheme_count: 1
schemes:
- description: Azure Active Directory OAuth2 Flow.
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
    scopes: 1
  name: azure_auth
  sources:
  - openapi/microsoft-azure-front-door-openapi.yml
  type: oauth2
slug: microsoft-azure-front-door-authentication
source_filename: microsoft-azure-front-door-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/microsoft-azure-front-door-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - implicit\nschemes:\n- name: azure_auth\n  type: oauth2\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n    scopes: 1\n  description: Azure Active Directory OAuth2 Flow.\n  sources:\n  - openapi/microsoft-azure-front-door-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-front-door/authentication/microsoft-azure-front-door-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- CDN
- Edge
- Global Routing
- Load Balancing
- WAF
---
