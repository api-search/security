---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: verifyvasp-enclave-api-api-openapi.yml
  format: yaml
  label: VerifyVASP Enclave API
  slug: verifyvasp-enclave-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyvasp/openapi/verifyvasp-enclave-api-api-openapi.yml
- filename: verifyvasp-vasp-api-api-openapi.yml
  format: yaml
  label: VerifyVASP VASP API
  slug: verifyvasp-vasp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyvasp/openapi/verifyvasp-vasp-api-api-openapi.yml
- filename: verifyvasp-vn-enclave-api-api-openapi.yml
  format: yaml
  label: VerifyVASP VN Enclave API
  slug: verifyvasp-vn-enclave-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyvasp/openapi/verifyvasp-vn-enclave-api-api-openapi.yml
- filename: verifyvasp-vn-vasp-api-api-openapi.yml
  format: yaml
  label: VerifyVASP VN VASP API
  slug: verifyvasp-vn-vasp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyvasp/openapi/verifyvasp-vn-vasp-api-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: VerifyVASP Authentication
name_suffix: Authentication
oauth_flows: []
overview: VerifyVASP secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: VerifyVASP
provider_slug: verifyvasp
scheme_count: 2
schemes:
- description: Token the Enclave sends when it calls the VASP-implemented APIs. Set with VEGA_VERIFICATION_AUTHORIZATION_TOKEN; the header name comes from VEGA_VERIFICATION_AUTHORIZATION_KEY ("If not set, default is `Authorization`.").
  docs: https://docs.verifyvasp.com/reference/travelrule-enclave-setup
  in: header
  name: ApiKeyAuth
  parameter: Bearer <VEGA_VERIFICATION_AUTHORIZATION_TOKEN>
  sources:
  - openapi/verifyvasp-tr-integration-steps-api-openapi.yml
  - openapi/verifyvasp-vn-integration-steps-api-openapi.yml
  type: apiKey
- description: An Access Key and Secret Key pair issued in the VerifyVASP Console after onboarding is approved. The docs say the key "is required when starting the Enclave and will be used to authenticate API calls between the Enclave server and the Central Server." It is supplied as the Enclave environment variables VEGA_ALLIANCE_ACCESS_KEY and VEGA_ALLIANCE_SECRET_KEY. "The Secret Key is displayed only once at the time of issuance." Reissuing a key automatically revokes the previous one.
  docs: https://docs.verifyvasp.com/reference/onboarding
  env_vars:
  - VEGA_ALLIANCE_ACCESS_KEY
  - VEGA_ALLIANCE_SECRET_KEY
  name: VerifyVASP API Key (Enclave to Central Server)
  type: apiKey
slug: verifyvasp-authentication
source_filename: verifyvasp-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.verifyvasp.com/reference/onboarding\ndocs: https://docs.verifyvasp.com/reference/onboarding\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Bearer <VEGA_VERIFICATION_AUTHORIZATION_TOKEN>\n  description: Token the Enclave sends when it calls the VASP-implemented APIs. Set with VEGA_VERIFICATION_AUTHORIZATION_TOKEN; the header name comes from VEGA_VERIFICATION_AUTHORIZATION_KEY (\"If not set, default is `Authorization`.\").\n  docs: https://docs.verifyvasp.com/reference/travelrule-enclave-setup\n  sources:\n  - openapi/verifyvasp-tr-integration-steps-api-openapi.yml\n  - openapi/verifyvasp-vn-integration-steps-api-openapi.yml\n- name: VerifyVASP API Key (Enclave to Central Server)\n  type: apiKey\n  description: An Access Key and Secret Key pair issued in the VerifyVASP Console after onboarding is approved. The docs say the key \"\
  is required when starting the Enclave and will be used to authenticate API calls between the Enclave server and the Central Server.\" It is supplied as the Enclave environment variables VEGA_ALLIANCE_ACCESS_KEY and VEGA_ALLIANCE_SECRET_KEY. \"The Secret Key is displayed only once at the time of issuance.\" Reissuing a key automatically revokes the previous one.\n  env_vars:\n  - VEGA_ALLIANCE_ACCESS_KEY\n  - VEGA_ALLIANCE_SECRET_KEY\n  docs: https://docs.verifyvasp.com/reference/onboarding\nnetwork_controls:\n- 'IP allowlisting between the Central Server and the Enclave Server is required: \"Yes, IP allowlisting is mandatory.\" (https://docs.verifyvasp.com/reference/faq-integration)'\n- The Enclave image is pulled from AWS ECR with AWS CLI credentials that you request by email from support@verifyvasp.com (https://docs.verifyvasp.com/reference/travelrule-enclave-setup).\n"
source_yaml_url: https://artifacts.apis.io/verifyvasp/authentication/verifyvasp-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Travel Rule
- Compliance
- RegTech
- Virtual Assets
- Cryptocurrency
- KYC
- AML
- Identity Verification
---
