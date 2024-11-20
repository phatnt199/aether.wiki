By default, Infra provide JWT authentication

```ts
class MyApplication extends DefaultRestApplication {
  ...

  configureSecurity() {
    this.logger.info('[configureSecurity] Initializing application security...');

    // Security - Authentication
    this.bind<string>(AuthenticateKeys.APPLICATION_SECRET).to(App.SECRET);
    this.bind<IAuthenticateTokenOptions>(AuthenticateKeys.TOKEN_OPTIONS).to({
      tokenSecret: Authentication.ACCESS_TOKEN_SECRET,
      tokenExpiresIn: Authentication.ACCESS_TOKEN_EXPIRES_IN,
      refreshSecret: Authentication.REFRESH_TOKEN_SECRET,
      refreshExpiresIn: Authentication.REFRESH_TOKEN_EXPIRES_IN,
    });
    this.component(AuthenticateComponent);

    ...
  }

  ...
}

```

With this binding, application will have 4 default controller (`BaseAuthController`) authentication endpoints:

```fs-path
<base_path>/auth/who-am-i
/base_path>/auth/sign-up
/base_path>/auth/sign-in
/base_path>/auth/change-password
```

These endpoints required an implemetation of `IAuthService` (default key: `'services.UserService'`)

[Rest configure options](https://github.com/phatnt199/lb-infra/blob/main/src/components/authenticate/types.ts#L23)

```ts
this.bind<IAuthenticateRestOptions>(AuthenticateKeys.REST_OPTIONS).to({
  restPath: "/custom-auth",
  serviceKey: "services.AuthService",
  signInRequest: SignInRequest,
  signUpRequest: SignUpRequest,
  changePasswordRequest: ChangePasswordRequest,
  requireAuthenticatedSignUp: false,
});
```

<hr>

#### Enable OAuth2 - Provider configuration

[OAuth2 configure options](https://github.com/phatnt199/lb-infra/blob/main/src/components/authenticate/types.ts#L45)

```ts
class MyApplication extends DefaultRestApplication {
  ...

  configureSecurity() {
    this.logger.info('[configureSecurity] Initializing application security...');

    // Security - Authentication
    this.bind<string>(AuthenticateKeys.APPLICATION_SECRET).to(App.SECRET);
    this.bind<IAuthenticateTokenOptions>(AuthenticateKeys.TOKEN_OPTIONS).to({
      tokenSecret: Authentication.ACCESS_TOKEN_SECRET,
      tokenExpiresIn: Authentication.ACCESS_TOKEN_EXPIRES_IN,
      refreshSecret: Authentication.REFRESH_TOKEN_SECRET,
      refreshExpiresIn: Authentication.REFRESH_TOKEN_EXPIRES_IN,
    });

    // [NEW CONFIG] Binding OAuth2 Configure
    this.bind<IAuthenticateOAuth2Options>(AuthenticateKeys.OAUTH2_OPTIONS).to({
      enable: true,
      handler: {type: 'authorization_code', authServiceKey: '<user_authentication_service_key>' }
    })

    this.component(AuthenticateComponent);

    ...
  }

  ...
}

```

**NOTICE:**

For `/sign-in` endpoint, `clientId` parameter in request body is required!

<hr>

#### Customize OAuth2 Provider View

With default binding, application will use internal `views` folder for rendering OAuth2 Auth Views.

`Default: <lb-infra>/dist/components/authenticate/views`

For customization, you can binding your own `views` folder by overriding env:

`APP_ENV_OAUTH2_VIEW_FOLDER=<your_own_views_folder>`

_Required:_

Customized `views` folders have to have 2 pages:

```
.
└── <your_own_views_folder>
    └── pages
        └── auth.ejs
        └── error.ejs
```

1. `auth.ejs` view:

   - Required a form with action `<basePath>/oauth2/auth`
   - 4 parameters: `username`, `password`, `token` and `redirectUrl`

   > Ps:

   - GET controller will provide: `title`, `action` (form action), `c` (token) and `r` (redirectUrl) though `payload` object
   - [Default auth.ejs](https://github.com/phatnt199/lb-infra/blob/main/src/components/authenticate/views/pages/auth.ejs)

2. `error.ejs`

   - Required `message` only

   > Ps:

   - [Default error.ejs](https://github.com/phatnt199/lb-infra/blob/main/src/components/authenticate/views/pages/error.ejs)

#### Enable OAuth2 - Client configuration

```ts

// -------------------------------------------------------------------------
class MyApplication extends DefaultRestApplication {
  ...

  configureSecurity() {
    this.logger.info('[configureSecurity] Initializing application security...');

    // Security - Authentication
    this.bind<string>(AuthenticateKeys.APPLICATION_SECRET).to(App.SECRET);
    this.bind<IAuthenticateTokenOptions>(AuthenticateKeys.TOKEN_OPTIONS).to({
      tokenSecret: Authentication.ACCESS_TOKEN_SECRET,
      tokenExpiresIn: Authentication.ACCESS_TOKEN_EXPIRES_IN,
      refreshSecret: Authentication.REFRESH_TOKEN_SECRET,
      refreshExpiresIn: Authentication.REFRESH_TOKEN_EXPIRES_IN,
    });

    // [NEW CONFIG] Binding OAuth2 Configure
    registerOAuth2Strategy(this, {
      strategyName: '<authenticate_strategy_name>',
      authenticateUrl: '<authenticate_provider_url>',
      authenticatePath: '<authenticate_provider_path>', // By default: /auth/who-am-i
    })

    this.component(AuthenticateComponent);

    ...
  }

  ...
}

// -------------------------------------------------------------------------
@authenticate('<authenticate_strategy_name>')
export class AccountController extends Controller {
    ...
}

```
