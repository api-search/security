---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postwharf-com-openapi-generated.yml
  format: yaml
  label: PostWharf API
  slug: postwharf-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postwharf-com/openapi/_ae-authored/postwharf-com-openapi-generated.yml
auth_types: []
description: PostWharf uses a workspace API key that is sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PostWharf Authentication
name_suffix: Authentication
oauth_flows: []
overview: PostWharf declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PostWharf
provider_slug: postwharf-com
scheme_count: 1
schemes:
- evidence: What they hold instead is a workspace API key, sent as a Bearer token, which can request a post to that workspace's channels and nothing outside it.
  header: Authorization
  location: header
  name: Workspace API key
  type: http-bearer
slug: postwharf-com-authentication
source_filename: postwharf-com-authentication.yml
source_heading: Authentication Profile
source_url: https://postwharf.com/blog/social-media-scheduling-api-authentication-checklist
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://postwharf.com/blog/social-media-scheduling-api-authentication-checklist\nsources:\n- https://postwharf.com/blog/social-media-scheduling-api-authentication-checklist\n- https://postwharf.com/blog/facebook-business-manager-setup-and-checks\n- https://postwharf.com/blog/instagram-creator-account-setup-and-best-uses\n- https://postwharf.com/blog/pinterest-business-account-setup-and-publishing\ndescription: PostWharf uses a workspace API key that is sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Workspace API key\n  evidence: What they hold instead is a workspace API key, sent as a Bearer token, which can request a post to that workspace's channels and nothing\n    outside it.\n  location: header\n  header: Authorization\ndocs: https://postwharf.com/blog/social-media-scheduling-api-authentication-checklist\n"
source_yaml_url: https://artifacts.apis.io/postwharf-com/authentication/postwharf-com-authentication.yml
summary_line: 1 scheme
tags:
- Social Media
- Publishing
- Automation
- Software-as-a-Service
---
