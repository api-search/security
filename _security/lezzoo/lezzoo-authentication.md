---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Lezzoo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lezzoo declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Lezzoo
provider_slug: lezzoo
scheme_count: 2
schemes:
- applies_to:
  - search
  - get_full_menu
  - search_merchant_products
  - get_product_details
  - get_top_searches
  - view_cart
  - add_to_cart
  - update_cart_item
  - remove_cart_item
  - clear_cart
  evidence: '"Browsing and cart tools are anonymous, and every tool declares whether it needs an account." (https://mcp.lezzoo.com/docs/reference)'
  name: none
  type: anonymous
- applies_to:
  - review_order
  - place_order
  - get_payment_methods
  - get_wallet_balance
  - get_payment_link
  - track_order
  - get_order_history
  - get_addresses
  - get_profile
  - order_again
  - auth_status
  - logout
  authorization_url: https://mcp.lezzoo.com/authorize
  client_authentication: none
  client_id_metadata_document_supported: true
  evidence: 'Docs: "Sign-in uses OAuth 2.0." Endpoints, grants, PKCE and scope read from the published authorization-server metadata (https://mcp.lezzoo.com/.well-known/oauth-authorization-server, HTTP 200). Token/authorize endpoints were recorded from metadata only and never called.'
  flows:
  - authorization_code
  - refresh_token
  issuer: https://mcp.lezzoo.com/
  name: lezzoo-oauth
  pkce: S256
  scopes:
  - lezzoo
  token_url: https://mcp.lezzoo.com/token
  type: oauth2
  user_verification: phone number + SMS one-time code
slug: lezzoo-authentication
source_filename: lezzoo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://mcp.lezzoo.com/docs/reference\n- https://mcp.lezzoo.com/.well-known/oauth-authorization-server\n- https://mcp.lezzoo.com/.well-known/oauth-protected-resource\ndocs: https://mcp.lezzoo.com/docs/reference\nname: Lezzoo authentication\nsummary: The Lezzoo MCP server needs no API key. Browsing, menu and cart tools are anonymous; account tools (profile, addresses, orders, checkout) require the customer to sign in through the connector's own OAuth 2.0 flow (phone number + one-time SMS code).\nschemes:\n- name: none\n  type: anonymous\n  applies_to: [search, get_full_menu, search_merchant_products, get_product_details, get_top_searches, view_cart, add_to_cart, update_cart_item, remove_cart_item, clear_cart]\n  evidence: '\"Browsing and cart tools are anonymous, and every tool declares whether it needs an account.\" (https://mcp.lezzoo.com/docs/reference)'\n- name: lezzoo-oauth\n  type: oauth2\n  flows: [authorization_code,\
  \ refresh_token]\n  pkce: S256\n  client_authentication: none\n  client_id_metadata_document_supported: true\n  issuer: https://mcp.lezzoo.com/\n  authorization_url: https://mcp.lezzoo.com/authorize\n  token_url: https://mcp.lezzoo.com/token\n  scopes: [lezzoo]\n  user_verification: phone number + SMS one-time code\n  applies_to: [review_order, place_order, get_payment_methods, get_wallet_balance, get_payment_link, track_order, get_order_history, get_addresses, get_profile, order_again, auth_status, logout]\n  evidence: 'Docs: \"Sign-in uses OAuth 2.0.\" Endpoints, grants, PKCE and scope read from the published authorization-server metadata (https://mcp.lezzoo.com/.well-known/oauth-authorization-server, HTTP 200). Token/authorize endpoints were recorded from metadata only and never called.'\nprotected_resource_metadata: https://mcp.lezzoo.com/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/lezzoo/authentication/lezzoo-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Food Delivery
- Grocery Delivery
- Super App
- Iraq
- Kurdistan
- MCP
- Commerce
---
