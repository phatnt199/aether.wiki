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

```
<base_path>/auth/who-am-i
/base_path>/auth/sign-up
/base_path>/auth/sign-in
/base_path>/auth/change-password
```

These endpoints required an implemetation of `IAuthService` (default key: `'services.UserService'`)

Custom binding: [Rest configure options](https://github.com/phatnt199/lb-infra/blob/main/src/components/authenticate/types.ts#L23)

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
