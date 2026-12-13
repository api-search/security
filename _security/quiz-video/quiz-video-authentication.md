---
anonymous_access: false
api_key_in: []
api_specs:
- filename: quiz-video-account-api-openapi.yml
  format: yaml
  label: Quiz.video Account API
  slug: quiz-video-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-account-api-openapi.yml
- filename: quiz-video-flashcards-api-openapi.yml
  format: yaml
  label: Quiz.video Flashcards API
  slug: quiz-video-flashcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-flashcards-api-openapi.yml
- filename: quiz-video-hooks-api-openapi.yml
  format: yaml
  label: Quiz.video Hooks API
  slug: quiz-video-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-hooks-api-openapi.yml
- filename: quiz-video-media-api-openapi.yml
  format: yaml
  label: Quiz.video Media API
  slug: quiz-video-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-media-api-openapi.yml
- filename: quiz-video-questions-api-openapi.yml
  format: yaml
  label: Quiz.video Questions API
  slug: quiz-video-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-questions-api-openapi.yml
- filename: quiz-video-quizzes-api-openapi.yml
  format: yaml
  label: Quiz.video Quizzes API
  slug: quiz-video-quizzes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-quizzes-api-openapi.yml
- filename: quiz-video-renders-api-openapi.yml
  format: yaml
  label: Quiz.video Renders API
  slug: quiz-video-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-renders-api-openapi.yml
- filename: quiz-video-status-api-openapi.yml
  format: yaml
  label: Quiz.video Status API
  slug: quiz-video-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-status-api-openapi.yml
- filename: quiz-video-templates-api-openapi.yml
  format: yaml
  label: Quiz.video Templates API
  slug: quiz-video-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-templates-api-openapi.yml
auth_types: []
description: Authentication methods for Quiz.Video API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Quiz.video Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quiz.video declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Quiz.video
provider_slug: quiz-video
scheme_count: 1
schemes:
- authorize_url: https://www.quiz.video/api/auth/oauth2/authorize
  evidence: 'Quiz.Video issues credentials in two ways, and both are tied to a human account that approved them: - **OAuth 2.1** with dynamic client registration, authorization code + PKCE, and refresh tokens.'
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: Register a client via POST https://www.quiz.video/api/auth/oauth2/register, then follow the authorization code with PKCE flow.
  name: OAuth 2.1 Authorization Code with PKCE
  scopes:
  - openid
  - offline_access
  - api:read
  - api:write
  type: oauth2
slug: quiz-video-authentication
source_filename: quiz-video-authentication.yml
source_heading: Authentication Profile
source_url: https://www.quiz.video/.well-known/oauth-protected-resource/api/v1
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.quiz.video/.well-known/oauth-protected-resource/api/v1\nsources:\n- https://www.quiz.video/.well-known/oauth-protected-resource/api/v1\n- https://www.quiz.video/.well-known/oauth-authorization-server\n- https://www.quiz.video/auth/sign-in/?callbackURL=%2Fapp%2Fsettings%2F\n- https://www.quiz.video/auth.md\ndescription: Authentication methods for Quiz.Video API\nschemes:\n- type: oauth2\n  name: OAuth 2.1 Authorization Code with PKCE\n  evidence: 'Quiz.Video issues credentials in two ways, and both are tied to a human account that approved them: - **OAuth 2.1** with dynamic\n    client registration, authorization code + PKCE, and refresh tokens.'\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://www.quiz.video/api/auth/oauth2/authorize\n  scopes:\n  - openid\n  - offline_access\n  - api:read\n  - api:write\n  how_to_obtain: Register a client\
  \ via POST https://www.quiz.video/api/auth/oauth2/register, then follow the authorization code with PKCE flow.\ndocs: https://www.quiz.video/.well-known/oauth-protected-resource/api/v1\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/quiz-video/authentication/quiz-video-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Video
- Quiz
- Short-form
- Social Media
- Company
---
