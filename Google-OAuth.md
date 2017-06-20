```POST /auths``` endpoint:

Sample Request
```
POST /api/v1/auths HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 7b48c23c-b397-b101-a99e-1c4c9610776d

{
	"auth": {
		"token": "eyJhbGciOiJSUzI1NiIsImtpZCI6ImRiNjc3YmJkYWU4YWI0ZTc5MmY3MTQyMDRiNGVlNGJhMmUwYmVjYjMifQ.eyJhenAiOiI0MjcwMjg4MTg0ODAtMTFhbzh0bDhsNzU4NWVjcmlvb3E2dmRhM2UwcHJqZ2EuYXBwcy5nb29nbGV1c2VyY29udGVudC5jb20iLCJhdWQiOiI0MjcwMjg4MTg0ODAtMTFhbzh0bDhsNzU4NWVjcmlvb3E2dmRhM2UwcHJqZ2EuYXBwcy5nb29nbGV1c2VyY29udGVudC5jb20iLCJzdWIiOiIxMTgwNDE2MjgyNDI4NjYwNDAzMDgiLCJoZCI6ImludHJlcGlkLmlvIiwiZW1haWwiOiJya29uaWtvZmZAaW50cmVwaWQuaW8iLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiYXRfaGFzaCI6IjVwNkZsWW1ENG5TYWEwNDdpdFdXMUEiLCJpc3MiOiJhY2NvdW50cy5nb29nbGUuY29tIiwiaWF0IjoxNDk3OTg1OTM5LCJleHAiOjE0OTc5ODk1MzksIm5hbWUiOiJSaWtpIEtvbmlrb2ZmIiwicGljdHVyZSI6Imh0dHBzOi8vbGg0Lmdvb2dsZXVzZXJjb250ZW50LmNvbS8tMktHUWF1QjllemcvQUFBQUFBQUFBQUkvQUFBQUFBQUFBQXMvOTJGNzktbzF6RkEvczk2LWMvcGhvdG8uanBnIiwiZ2l2ZW5fbmFtZSI6IlJpa2kiLCJmYW1pbHlfbmFtZSI6Iktvbmlrb2ZmIiwibG9jYWxlIjoiZW4ifQ.Di5RgbrYL7f3OzQo7jNWiaH97pAez12hQD8UBFZPajyVDWWZ2KIUuA1Y8-4-HQp11vquej9CjZukDLoQCv9iIKANP9WgnWxjDhy9FOXI60pJz_AAOev3DY4i7lRsOmYmXVz_nnfapmQG7MLBwzRGW1Fg-9jjHII_CJhIH_alJ-dNtWSrFcGBAWX7DVwg8D6kwL4oFppYO9LQ8MMIR8GT9XalniFZNqlOEbQ4I-VPVsnmFXCb07KqWy8xkEqY2ntDp0JHqyf-lr8wML8JpJte9aTD56zj0EBx0wuL84xkQDXQmG1P54DfcimH5Hg806DJtf5Nff_soYLjd93EvGABkA"
	}
}
```

Sample Response
```
{
    "auth": {
        "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIwNWM1NDFjOS04NDFiLTQxNTItODVjNi04MmNmNjBjYTVlOTIiLCJleHAiOjE1MDA1Nzc5NTB9.DQYBfNKNWtdC4efdfHEBPOfQKG91GiLtUW9-9GHvagg",
        "user": {
            "id": "05c541c9-841b-4152-85c6-82cf60ca5e92",
            "name": "Riki Konikoff",
            "google_identity": {
                "id": "c20d1ec9-0a1a-4688-a602-dacb4dde58ed",
                "email": "rkonikoff@intrepid.io",
                "image": "https://lh4.googleusercontent.com/-2KGQauB9ezg/AAAAAAAAAAI/AAAAAAAAAAs/92F79-o1zFA/s96-c/photo.jpg",
                "provider": "google",
                "uid": "118041628242866040308",
                "user_id": "05c541c9-841b-4152-85c6-82cf60ca5e92",
                "created_at": "2017-06-20T19:12:30.763Z",
                "updated_at": "2017-06-20T19:12:30.763Z"
            }
        }
    }
}
```

***
Sample bad request
```
POST /api/v1/auths HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 4c11f41b-ff6b-4d12-80f0-cb6ae58a0e7e

{
	"auth": {
		"token": "not a good token"
	}
}
```
Sample bad response
```
{
    "status": 500,
    "error": "Internal Server Error",
    "exception": "#<Api::V1::ApiController::UnauthorizedAccess: Api::V1::ApiController::UnauthorizedAccess>",
    "traces": {
        "Application Trace": [
            {
                "id": 0,
                "trace": "app/services/google_authenticator.rb:13:in `perform'"
            },
            {
                "id": 1,
                "trace": "app/services/google_authenticator.rb:9:in `perform'"
            },
            {
                "id": 2,
                "trace": "app/controllers/api/v1/auths_controller.rb:3:in `create'"
            }
        ],
        "Framework Trace": [
            {
                "id": 3,
                "trace": "actionpack (5.1.1) lib/action_controller/metal/basic_implicit_render.rb:4:in `send_action'"
            },
            {
                "id": 4,
                "trace": "actionpack (5.1.1) lib/abstract_controller/base.rb:186:in `process_action'"
            },
            {
                "id": 5,
                "trace": "actionpack (5.1.1) lib/action_controller/metal/rendering.rb:30:in `process_action'"
            },
            {
                "id": 6,
                "trace": "actionpack (5.1.1) lib/abstract_controller/callbacks.rb:20:in `block in process_action'"
            },
            {
                "id": 7,
                "trace": "activesupport (5.1.1) lib/active_support/callbacks.rb:97:in `run_callbacks'"
            },
            {
                "id": 8,
                "trace": "actionpack (5.1.1) lib/abstract_controller/callbacks.rb:19:in `process_action'"
            },
            {
                "id": 9,
                "trace": "actionpack (5.1.1) lib/action_controller/metal/rescue.rb:20:in `process_action'"
            },
            {
                "id": 10,
                "trace": "actionpack (5.1.1) lib/action_controller/metal/instrumentation.rb:32:in `block in process_action'"
            },
            {
                "id": 11,
                "trace": "activesupport (5.1.1) lib/active_support/notifications.rb:166:in `block in instrument'"
            },
            {
                "id": 12,
                "trace": "activesupport (5.1.1) lib/active_support/notifications/instrumenter.rb:21:in `instrument'"
            },
            {
                "id": 13,
                "trace": "activesupport (5.1.1) lib/active_support/notifications.rb:166:in `instrument'"
            },
            {
                "id": 14,
                "trace": "actionpack (5.1.1) lib/action_controller/metal/instrumentation.rb:30:in `process_action'"
            },
            {
                "id": 15,
                "trace": "actionpack (5.1.1) lib/action_controller/metal/params_wrapper.rb:252:in `process_action'"
            },
            {
                "id": 16,
                "trace": "activerecord (5.1.1) lib/active_record/railties/controller_runtime.rb:22:in `process_action'"
            },
            {
                "id": 17,
                "trace": "actionpack (5.1.1) lib/abstract_controller/base.rb:124:in `process'"
            },
            {
                "id": 18,
                "trace": "actionpack (5.1.1) lib/action_controller/metal.rb:189:in `dispatch'"
            },
            {
                "id": 19,
                "trace": "actionpack (5.1.1) lib/action_controller/metal.rb:253:in `dispatch'"
            },
            {
                "id": 20,
                "trace": "actionpack (5.1.1) lib/action_dispatch/routing/route_set.rb:49:in `dispatch'"
            },
            {
                "id": 21,
                "trace": "actionpack (5.1.1) lib/action_dispatch/routing/route_set.rb:31:in `serve'"
            },
            {
                "id": 22,
                "trace": "actionpack (5.1.1) lib/action_dispatch/journey/router.rb:46:in `block in serve'"
            },
            {
                "id": 23,
                "trace": "actionpack (5.1.1) lib/action_dispatch/journey/router.rb:33:in `each'"
            },
            {
                "id": 24,
                "trace": "actionpack (5.1.1) lib/action_dispatch/journey/router.rb:33:in `serve'"
            },
            {
                "id": 25,
                "trace": "actionpack (5.1.1) lib/action_dispatch/routing/route_set.rb:832:in `call'"
            },
            {
                "id": 26,
                "trace": "warden (1.2.7) lib/warden/manager.rb:36:in `block in call'"
            },
            {
                "id": 27,
                "trace": "warden (1.2.7) lib/warden/manager.rb:35:in `catch'"
            },
            {
                "id": 28,
                "trace": "warden (1.2.7) lib/warden/manager.rb:35:in `call'"
            },
            {
                "id": 29,
                "trace": "versionist (1.5.0) lib/versionist/middleware.rb:39:in `_call'"
            },
            {
                "id": 30,
                "trace": "versionist (1.5.0) lib/versionist/middleware.rb:17:in `call'"
            },
            {
                "id": 31,
                "trace": "rack (2.0.3) lib/rack/etag.rb:25:in `call'"
            },
            {
                "id": 32,
                "trace": "rack (2.0.3) lib/rack/conditional_get.rb:38:in `call'"
            },
            {
                "id": 33,
                "trace": "rack (2.0.3) lib/rack/head.rb:12:in `call'"
            },
            {
                "id": 34,
                "trace": "activerecord (5.1.1) lib/active_record/migration.rb:556:in `call'"
            },
            {
                "id": 35,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/callbacks.rb:26:in `block in call'"
            },
            {
                "id": 36,
                "trace": "activesupport (5.1.1) lib/active_support/callbacks.rb:97:in `run_callbacks'"
            },
            {
                "id": 37,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/callbacks.rb:24:in `call'"
            },
            {
                "id": 38,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/executor.rb:12:in `call'"
            },
            {
                "id": 39,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/debug_exceptions.rb:59:in `call'"
            },
            {
                "id": 40,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/show_exceptions.rb:31:in `call'"
            },
            {
                "id": 41,
                "trace": "railties (5.1.1) lib/rails/rack/logger.rb:36:in `call_app'"
            },
            {
                "id": 42,
                "trace": "railties (5.1.1) lib/rails/rack/logger.rb:24:in `block in call'"
            },
            {
                "id": 43,
                "trace": "activesupport (5.1.1) lib/active_support/tagged_logging.rb:69:in `block in tagged'"
            },
            {
                "id": 44,
                "trace": "activesupport (5.1.1) lib/active_support/tagged_logging.rb:26:in `tagged'"
            },
            {
                "id": 45,
                "trace": "activesupport (5.1.1) lib/active_support/tagged_logging.rb:69:in `tagged'"
            },
            {
                "id": 46,
                "trace": "railties (5.1.1) lib/rails/rack/logger.rb:24:in `call'"
            },
            {
                "id": 47,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/remote_ip.rb:79:in `call'"
            },
            {
                "id": 48,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/request_id.rb:25:in `call'"
            },
            {
                "id": 49,
                "trace": "rack (2.0.3) lib/rack/runtime.rb:22:in `call'"
            },
            {
                "id": 50,
                "trace": "activesupport (5.1.1) lib/active_support/cache/strategy/local_cache_middleware.rb:27:in `call'"
            },
            {
                "id": 51,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/executor.rb:12:in `call'"
            },
            {
                "id": 52,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/static.rb:125:in `call'"
            },
            {
                "id": 53,
                "trace": "rack (2.0.3) lib/rack/sendfile.rb:111:in `call'"
            },
            {
                "id": 54,
                "trace": "railties (5.1.1) lib/rails/engine.rb:522:in `call'"
            },
            {
                "id": 55,
                "trace": "puma (3.9.1) lib/puma/configuration.rb:224:in `call'"
            },
            {
                "id": 56,
                "trace": "puma (3.9.1) lib/puma/server.rb:602:in `handle_request'"
            },
            {
                "id": 57,
                "trace": "puma (3.9.1) lib/puma/server.rb:435:in `process_client'"
            },
            {
                "id": 58,
                "trace": "puma (3.9.1) lib/puma/server.rb:299:in `block in run'"
            },
            {
                "id": 59,
                "trace": "puma (3.9.1) lib/puma/thread_pool.rb:120:in `block in spawn_thread'"
            }
        ],
        "Full Trace": [
            {
                "id": 0,
                "trace": "app/services/google_authenticator.rb:13:in `perform'"
            },
            {
                "id": 1,
                "trace": "app/services/google_authenticator.rb:9:in `perform'"
            },
            {
                "id": 2,
                "trace": "app/controllers/api/v1/auths_controller.rb:3:in `create'"
            },
            {
                "id": 3,
                "trace": "actionpack (5.1.1) lib/action_controller/metal/basic_implicit_render.rb:4:in `send_action'"
            },
            {
                "id": 4,
                "trace": "actionpack (5.1.1) lib/abstract_controller/base.rb:186:in `process_action'"
            },
            {
                "id": 5,
                "trace": "actionpack (5.1.1) lib/action_controller/metal/rendering.rb:30:in `process_action'"
            },
            {
                "id": 6,
                "trace": "actionpack (5.1.1) lib/abstract_controller/callbacks.rb:20:in `block in process_action'"
            },
            {
                "id": 7,
                "trace": "activesupport (5.1.1) lib/active_support/callbacks.rb:97:in `run_callbacks'"
            },
            {
                "id": 8,
                "trace": "actionpack (5.1.1) lib/abstract_controller/callbacks.rb:19:in `process_action'"
            },
            {
                "id": 9,
                "trace": "actionpack (5.1.1) lib/action_controller/metal/rescue.rb:20:in `process_action'"
            },
            {
                "id": 10,
                "trace": "actionpack (5.1.1) lib/action_controller/metal/instrumentation.rb:32:in `block in process_action'"
            },
            {
                "id": 11,
                "trace": "activesupport (5.1.1) lib/active_support/notifications.rb:166:in `block in instrument'"
            },
            {
                "id": 12,
                "trace": "activesupport (5.1.1) lib/active_support/notifications/instrumenter.rb:21:in `instrument'"
            },
            {
                "id": 13,
                "trace": "activesupport (5.1.1) lib/active_support/notifications.rb:166:in `instrument'"
            },
            {
                "id": 14,
                "trace": "actionpack (5.1.1) lib/action_controller/metal/instrumentation.rb:30:in `process_action'"
            },
            {
                "id": 15,
                "trace": "actionpack (5.1.1) lib/action_controller/metal/params_wrapper.rb:252:in `process_action'"
            },
            {
                "id": 16,
                "trace": "activerecord (5.1.1) lib/active_record/railties/controller_runtime.rb:22:in `process_action'"
            },
            {
                "id": 17,
                "trace": "actionpack (5.1.1) lib/abstract_controller/base.rb:124:in `process'"
            },
            {
                "id": 18,
                "trace": "actionpack (5.1.1) lib/action_controller/metal.rb:189:in `dispatch'"
            },
            {
                "id": 19,
                "trace": "actionpack (5.1.1) lib/action_controller/metal.rb:253:in `dispatch'"
            },
            {
                "id": 20,
                "trace": "actionpack (5.1.1) lib/action_dispatch/routing/route_set.rb:49:in `dispatch'"
            },
            {
                "id": 21,
                "trace": "actionpack (5.1.1) lib/action_dispatch/routing/route_set.rb:31:in `serve'"
            },
            {
                "id": 22,
                "trace": "actionpack (5.1.1) lib/action_dispatch/journey/router.rb:46:in `block in serve'"
            },
            {
                "id": 23,
                "trace": "actionpack (5.1.1) lib/action_dispatch/journey/router.rb:33:in `each'"
            },
            {
                "id": 24,
                "trace": "actionpack (5.1.1) lib/action_dispatch/journey/router.rb:33:in `serve'"
            },
            {
                "id": 25,
                "trace": "actionpack (5.1.1) lib/action_dispatch/routing/route_set.rb:832:in `call'"
            },
            {
                "id": 26,
                "trace": "warden (1.2.7) lib/warden/manager.rb:36:in `block in call'"
            },
            {
                "id": 27,
                "trace": "warden (1.2.7) lib/warden/manager.rb:35:in `catch'"
            },
            {
                "id": 28,
                "trace": "warden (1.2.7) lib/warden/manager.rb:35:in `call'"
            },
            {
                "id": 29,
                "trace": "versionist (1.5.0) lib/versionist/middleware.rb:39:in `_call'"
            },
            {
                "id": 30,
                "trace": "versionist (1.5.0) lib/versionist/middleware.rb:17:in `call'"
            },
            {
                "id": 31,
                "trace": "rack (2.0.3) lib/rack/etag.rb:25:in `call'"
            },
            {
                "id": 32,
                "trace": "rack (2.0.3) lib/rack/conditional_get.rb:38:in `call'"
            },
            {
                "id": 33,
                "trace": "rack (2.0.3) lib/rack/head.rb:12:in `call'"
            },
            {
                "id": 34,
                "trace": "activerecord (5.1.1) lib/active_record/migration.rb:556:in `call'"
            },
            {
                "id": 35,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/callbacks.rb:26:in `block in call'"
            },
            {
                "id": 36,
                "trace": "activesupport (5.1.1) lib/active_support/callbacks.rb:97:in `run_callbacks'"
            },
            {
                "id": 37,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/callbacks.rb:24:in `call'"
            },
            {
                "id": 38,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/executor.rb:12:in `call'"
            },
            {
                "id": 39,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/debug_exceptions.rb:59:in `call'"
            },
            {
                "id": 40,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/show_exceptions.rb:31:in `call'"
            },
            {
                "id": 41,
                "trace": "railties (5.1.1) lib/rails/rack/logger.rb:36:in `call_app'"
            },
            {
                "id": 42,
                "trace": "railties (5.1.1) lib/rails/rack/logger.rb:24:in `block in call'"
            },
            {
                "id": 43,
                "trace": "activesupport (5.1.1) lib/active_support/tagged_logging.rb:69:in `block in tagged'"
            },
            {
                "id": 44,
                "trace": "activesupport (5.1.1) lib/active_support/tagged_logging.rb:26:in `tagged'"
            },
            {
                "id": 45,
                "trace": "activesupport (5.1.1) lib/active_support/tagged_logging.rb:69:in `tagged'"
            },
            {
                "id": 46,
                "trace": "railties (5.1.1) lib/rails/rack/logger.rb:24:in `call'"
            },
            {
                "id": 47,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/remote_ip.rb:79:in `call'"
            },
            {
                "id": 48,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/request_id.rb:25:in `call'"
            },
            {
                "id": 49,
                "trace": "rack (2.0.3) lib/rack/runtime.rb:22:in `call'"
            },
            {
                "id": 50,
                "trace": "activesupport (5.1.1) lib/active_support/cache/strategy/local_cache_middleware.rb:27:in `call'"
            },
            {
                "id": 51,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/executor.rb:12:in `call'"
            },
            {
                "id": 52,
                "trace": "actionpack (5.1.1) lib/action_dispatch/middleware/static.rb:125:in `call'"
            },
            {
                "id": 53,
                "trace": "rack (2.0.3) lib/rack/sendfile.rb:111:in `call'"
            },
            {
                "id": 54,
                "trace": "railties (5.1.1) lib/rails/engine.rb:522:in `call'"
            },
            {
                "id": 55,
                "trace": "puma (3.9.1) lib/puma/configuration.rb:224:in `call'"
            },
            {
                "id": 56,
                "trace": "puma (3.9.1) lib/puma/server.rb:602:in `handle_request'"
            },
            {
                "id": 57,
                "trace": "puma (3.9.1) lib/puma/server.rb:435:in `process_client'"
            },
            {
                "id": 58,
                "trace": "puma (3.9.1) lib/puma/server.rb:299:in `block in run'"
            },
            {
                "id": 59,
                "trace": "puma (3.9.1) lib/puma/thread_pool.rb:120:in `block in spawn_thread'"
            }
        ]
    }
}
```