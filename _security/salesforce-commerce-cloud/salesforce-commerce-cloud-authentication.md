---
anonymous_access: false
api_key_in: []
api_specs:
- filename: salesforce-commerce-cloud-shopper-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Shopper API
  slug: salesforce-commerce-cloud-shopper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-shopper-api-openapi.yml
- filename: salesforce-commerce-cloud-tenants-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Tenants API
  slug: salesforce-commerce-cloud-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-tenants-api-openapi.yml
- filename: salesforce-commerce-cloud-turnstile-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Turnstile API
  slug: salesforce-commerce-cloud-turnstile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-turnstile-api-openapi.yml
- filename: salesforce-commerce-cloud-organizations-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Organizations API
  slug: salesforce-commerce-cloud-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-organizations-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: derived
name: Salesforce Commerce Cloud Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- clientCredentials
overview: Salesforce Commerce Cloud secures its APIs with http and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and clientCredentials flow(s).
provider_name: Salesforce Commerce Cloud
provider_slug: salesforce-commerce-cloud
scheme_count: 4
schemes:
- bearerFormat: JWT
  description: A security scheme that supplements SLAS Administration APIs that are secured with an B2c Commerce Account Manager JWT. This security scheme expects a valid B2C Commerce Account Manager Bearer token passed in the Authorization header to permit API access.
  name: BearerToken
  scheme: bearer
  sources:
  - openapi/salesforce-commerce-cloud-auth-admin-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-api-openapi.yml
  type: http
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA s"
  flows:
  - flow: clientCredentials
    scopes: 4
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  sources:
  - openapi/salesforce-commerce-cloud-auth-api-openapi.yml
  - openapi/salesforce-commerce-cloud-campaigns-api-openapi.yml
  - openapi/salesforce-commerce-cloud-catalogs-api-openapi.yml
  - openapi/salesforce-commerce-cloud-coupons-api-openapi.yml
  - openapi/salesforce-commerce-cloud-customers-api-openapi.yml
  - openapi/salesforce-commerce-cloud-gift-certificates-api-openapi.yml
  - openapi/salesforce-commerce-cloud-orders-api-openapi.yml
  - openapi/salesforce-commerce-cloud-products-api-openapi.yml
  - openapi/salesforce-commerce-cloud-promotions-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-availability-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-consents-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-context-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-experience-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-payments-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-products-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-promotions-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-search-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-seo-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-stores-api-openapi.yml
  - openapi/salesforce-commerce-cloud-zones-api-openapi.yml
  type: oauth2
- description: "`ShopperTokenTsob` (TSOB = trusted system on behalf) is a child of the `ShopperToken` security scheme and extends the functionality of `ShopperToken` for specific use cases. \nA token of type `ShopperTokenTsob` allows you to access Shopper API endpoints, including OCAPI and B2C Commerce API for headless applications. \nOther than endpoints that require this specific subtype, you can access all other"
  flows:
  - flow: clientCredentials
    scopes: 2
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/trusted-system/token
  name: ShopperTokenTsob
  sources:
  - openapi/salesforce-commerce-cloud-orders-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-availability-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-consents-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-context-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-experience-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-payments-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-products-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-promotions-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-search-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-seo-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-stores-api-openapi.yml
  type: oauth2
- description: '`RegisteredShopperToken` is a child of the `ShopperToken` security scheme and restricts access to a **registered (authenticated) shopper**. Access is only granted to a shopper token that represents a registered shopper; a guest shopper token is rejected.

    Endpoints secured with `RegisteredShopperToken` operate on identity-bound resources of a registered shopper, such as their addresses, payment ins'
  flows:
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: RegisteredShopperToken
  sources:
  - openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml
  - openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml
  type: oauth2
slug: salesforce-commerce-cloud-authentication
source_filename: salesforce-commerce-cloud-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/salesforce-commerce-cloud-auth-admin-api-openapi.yml, openapi/salesforce-commerce-cloud-auth-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-campaigns-api-openapi.yml, openapi/salesforce-commerce-cloud-catalogs-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-coupons-api-openapi.yml, openapi/salesforce-commerce-cloud-customers-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-gift-certificates-api-openapi.yml, openapi/salesforce-commerce-cloud-orders-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-products-api-openapi.yml, openapi/salesforce-commerce-cloud-promotions-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-shopper-api-openapi.yml, openapi/salesforce-commerce-cloud-shopper-availability-api-openapi.yml\n  ...\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  - clientCredentials\nschemes:\n- name: BearerToken\n  type: http\n  scheme: bearer\n  bearerFormat:\
  \ JWT\n  description: A security scheme that supplements SLAS Administration APIs that are secured\n    with an B2c Commerce Account Manager JWT. This security scheme expects a valid B2C Commerce\n    Account Manager Bearer token passed in the Authorization header to permit API access.\n  sources:\n  - openapi/salesforce-commerce-cloud-auth-admin-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-api-openapi.yml\n- name: ShopperToken\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n    scopes: 4\n  - flow: authorizationCode\n    authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n    scopes: 4\n  description: \"ShopperToken authentication\
  \ follows the authorization code grant flow, as defined\\\n    \\ by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private),\\\n    \\ this authorization flow has further requirements. \\nFor a detailed description of the\\\n    \\ authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\\n\\\n    A s\"\n  sources:\n  - openapi/salesforce-commerce-cloud-auth-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-campaigns-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-catalogs-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-coupons-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-customers-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-gift-certificates-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-orders-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-products-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-promotions-api-openapi.yml\n\
  \  - openapi/salesforce-commerce-cloud-shopper-availability-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-consents-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-context-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-experience-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-payments-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-products-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-promotions-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-search-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-seo-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-stores-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-zones-api-openapi.yml\n- name:\
  \ ShopperTokenTsob\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/trusted-system/token\n    scopes: 2\n  description: \"`ShopperTokenTsob` (TSOB = trusted system on behalf) is a child of the `ShopperToken`\\\n    \\ security scheme and extends the functionality of `ShopperToken` for specific use cases.\\\n    \\ \\nA token of type `ShopperTokenTsob` allows you to access Shopper API endpoints, including\\\n    \\ OCAPI and B2C Commerce API for headless applications. \\nOther than endpoints that require\\\n    \\ this specific subtype, you can access all other\"\n  sources:\n  - openapi/salesforce-commerce-cloud-orders-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-availability-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-consents-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-context-api-openapi.yml\n\
  \  - openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-experience-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-payments-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-products-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-promotions-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-search-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-seo-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-stores-api-openapi.yml\n- name: RegisteredShopperToken\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n \
  \   scopes: 2\n  description: |-\n    `RegisteredShopperToken` is a child of the `ShopperToken` security scheme and restricts access to a **registered (authenticated) shopper**. Access is only granted to a shopper token that represents a registered shopper; a guest shopper token is rejected.\n    Endpoints secured with `RegisteredShopperToken` operate on identity-bound resources of a registered shopper, such as their addresses, payment ins\n  sources:\n  - openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml\n  - openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/salesforce-commerce-cloud/authentication/salesforce-commerce-cloud-authentication.yml
summary_line: http/oauth2 · 4 schemes
tags:
- Commerce
- E-Commerce
- Headless Commerce
- Salesforce
- B2C Commerce
- B2B Commerce
- Demandware
---
