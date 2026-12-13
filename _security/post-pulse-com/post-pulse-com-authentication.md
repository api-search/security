---
anonymous_access: false
api_key_in: []
api_specs:
- filename: post-pulse-com-openapi-generated.yml
  format: yaml
  label: PostPulse API
  slug: post-pulse-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-pulse-com/openapi/_ae-authored/post-pulse-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PostPulse Authentication
name_suffix: Authentication
oauth_flows: []
overview: PostPulse declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PostPulse
provider_slug: post-pulse-com
scheme_count: 1
schemes:
- authorize_url: https://www.facebook.com/v23.0/dialog/oauth?client_id={app_id}&redirect_uri={your_redirect_uri}&scope=pages_manage_posts,pages_read_engagement,public_profile&response_type=code&state={csrf_token}
  evidence: 'Step 1 — Get an Authorization Code Direct the user to the platform-specific authorization URL: Facebook: https://www.facebook.com/v23.0/dialog/oauth?client_id={app_id}&redirect_uri={your_redirect_uri}&scope=pages_manage_posts,pages_read_engagement,public_profile&response_type=code&state={csrf_token}'
  flows:
  - authorization_code
  how_to_obtain: Obtain a Facebook App ID (client_id) and App Secret (client_secret) from Meta for Developers, then direct the user to the authorization URL to receive an authorization code.
  name: Meta OAuth
  scopes:
  - pages_manage_posts
  - pages_read_engagement
  - public_profile
  type: oauth2
slug: post-pulse-com-authentication
source_filename: post-pulse-com-authentication.yml
source_heading: Authentication Profile
source_url: https://dev.post-pulse.com/blog/oauth-token-management
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://dev.post-pulse.com/blog/oauth-token-management\nsources:\n- https://dev.post-pulse.com/blog/oauth-token-management\n- https://dev.post-pulse.com/blog/api-authentication-methods\n- https://dev.post-pulse.com/blog/api-key-management\n- https://dev.post-pulse.com/blog/meta-oauth-token-lifecycle\nschemes:\n- type: oauth2\n  name: Meta OAuth\n  evidence: 'Step 1 — Get an Authorization Code Direct the user to the platform-specific authorization URL: Facebook: https://www.facebook.com/v23.0/dialog/oauth?client_id={app_id}&redirect_uri={your_redirect_uri}&scope=pages_manage_posts,pages_read_engagement,public_profile&response_type=code&state={csrf_token}'\n  flows:\n  - authorization_code\n  authorize_url: https://www.facebook.com/v23.0/dialog/oauth?client_id={app_id}&redirect_uri={your_redirect_uri}&scope=pages_manage_posts,pages_read_engagement,public_profile&response_type=code&state={csrf_token}\n\
  \  scopes:\n  - pages_manage_posts\n  - pages_read_engagement\n  - public_profile\n  how_to_obtain: Obtain a Facebook App ID (client_id) and App Secret (client_secret) from Meta for Developers, then direct the user to the authorization\n    URL to receive an authorization code.\ndocs: https://dev.post-pulse.com/blog/oauth-token-management\n"
source_yaml_url: https://artifacts.apis.io/post-pulse-com/authentication/post-pulse-com-authentication.yml
summary_line: 1 scheme
tags:
- Social Media
- Automation
- Artificial Intelligence
- Integration
- Marketing
---
