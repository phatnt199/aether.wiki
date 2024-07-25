
## The highest level of Lb-infra is `Application`

### Application:

In Lb-infra we can extends from 2 kind of classes:

- `BaseApplication`: This abstract class is very basic which extends from `Loopback 4`
- `DefaultRestApplication`: This is a class that implements `BaseApplication` class.

#### Class Diagram for Application Layer:

```mermaid
---
title: Application Layer
---
classDiagram
    note for BootMixin "Loopback4"
    note for MyApplication "This class can be define by your own"
    BootMixin <|-- BaseApplication: extends
    BaseApplication <|-- DefaultRestApplication: extends
    Application <|.. BaseApplication : implements
    BaseApplication<|-- MyApplication : extends
    DefaultRestApplication<|-- MyApplication : extends
    class BootMixin{ }
    class Application{
      <<interface>>
      + models: Set~string~

      + staticConfigure() void
      + getProjectRoot() void
      + preConfigure() void
      + postConfigure() void
    }
    class BaseApplication {
      <<Abstract>>
      # logger: ApplicationLogger
      + models: Set~string~

      + staticConfigure()* void
      + getProjectRoot()* void
      + validateEnv()* EnvironmentResult
      + declareModels()* void
      + preConfigure()* void
      + postConfigure()* void
    }
    class DefaultRestApplication {
      <<Abstract>>
      # applicationRoles: string[]

      + DefaultRestApplication(opt) void
      + getApplicationRoles () string[]
      + validateEnv() EnvironmentResult
      + declareModels() Set~string~
      + configMigration() void
      + preConfigure() void
    }
    class MyApplication { }
```

<i> -> We have to extends from 1 of those classes to create a new application.</i>

#### Usage Application with DefaultRestApplication:

```ts
import { DefaultRestApplication } from '@lb/infra';

class MyApplication extends DefaultRestApplication {
  constructor(serverOptions: ApplicationConfig = {}) {
    super({ serverOptions });
  }

//Run application
const serverProps = {
  port: +(process.env.APP_ENV_SERVER_PORT ?? 3000),
  host: process.env.APP_ENV_SERVER_HOST,
  basePath: process.env.APP_ENV_SERVER_BASE_PATH,
};

export const beConfigs = {
  rest: {
    ...serverProps,
    gracePeriodForClose: 5000,
    openApiSpec: {
      endpointMapping: {
        '/openapi.json': { version: '3.0.0', format: 'json' },
        '/openapi.yaml': { version: '3.0.0', format: 'yaml' },
      },
      servers: [{ url: process.env.APP_ENV_APPLICATION_EXPLORER_URL }],
    },
    cors: {
      origin: '*',
      methods: 'GET,HEAD,PUT,PATCH,POST,DELETE,OPTIONS',
      preflightContinue: false,
      optionsSuccessStatus: 204,
      maxAge: 86400,
      credentials: true,
    },
    requestBodyParser: {
      json: { limit: '10mb' },
    },
  },
};

const runApplication = async () => {
  const app = new MyApplication(beConfigs);
  applicationContext.bind(BindingKeys.APPLICATION_INSTANCE).to(app);

  logger.info(' Getting ready to start up %s Application...', applicationName);
  await app.boot();
  await app.start();

  const logFolder = path.resolve(__dirname, process.env.APP_ENV_LOGGER_FOLDER_PATH ?? '').toString();
  const { url } = app.restServer;
  logger.info(' %s Server is now running...', applicationName);
  logger.info(' Server URL: %s', url);
  logger.info(' Log folder: %s', logFolder);
  return app;
};
```

### Models:

#### Base Models:

We have a set of base models which **enhanced** default models of Loopback4:

- **BaseEntity**: extends class `Entity` by default of Loopback 4

```ts
class BaseEntity extends Entity {}
```

- **BaseIdEntity**: extends class `BaseEntity`, override property `id` with type `number` and `generated: true`

```ts
class BaseIdEntity extends BaseEntity {
  @property({ type: 'number', id: true, generated: true })
  id: number;
}
```

- **BaseStringIdEntity**: extends `BaseEntity`, override id with type `string` and `generated: true`

```ts
class BaseStringIdEntity extends BaseEntity {
  @property({ type: 'string', id: true })
  id: string;
}
```

- **BaseKVEntity**: extends `BaseEntity` property `type: object`, `payload: any`

```ts
class BaseKVEntity extends BaseEntity {
  @property({ type: 'object' })
  payload: any;
}
```

- **BaseTzEntity**: extends `TzMixin`, input of `TzMixin` is `BaseIdEntity` class

```ts
class BaseTzEntity extends TzMixin(BaseIdEntity) {}
```

- **BaseUserAuditTzEntity**: extends `UserAuditMixin`, input of `UserAuditMixin` is `BaseTzEntity` class

```ts
class BaseUserAuditTzEntity extends UserAuditMixin(BaseTzEntity) {}
```

- **BaseUserAuditTzEntity**: extends `DataTypeMixin`, input of `DataTypeMixin` is `BaseTzEntity` class

```ts
class BaseDataTypeTzEntity extends DataTypeMixin(BaseTzEntity) {}
```

- **BaseTextSearchTzEntity**: extends `TextSearchMixin`, input of `TextSearchMixin` is `BaseTzEntity` class

```ts
class BaseTextSearchTzEntity extends TextSearchMixin(BaseTzEntity) {}
```

#### Enhanced Custom Models from Base Models:

Instead of create models by hand we have:

- `defineUser()`: return User model.
- `defineRole()`: return Role model.
- `definePermission()`: return Permission model.
- `definePermissionMapping()`: return PermissionMapping model.
- `defineUserRole()`: return UserRole model extends `PrincipalMixin` with principal class is Role.

##### 2. Usage enhanced models:

1. You can define models based on 5 function defined above.
2. You can reuse the models which implemented from 5 those above.

```ts
// An example of using one of 5 function defined models before.
// user-role.model.ts which implemented defineUserRole()
const BaseUserRole = defineUserRole();

@model({
  settings: {
    postgresql: {
      schema: 'public',
      table: 'UserRole',
    },
    hiddenProperties: ['createdAt', 'modifiedAt'],
  },
})
export class UserRole extends BaseUserRole {
  constructor(data?: Partial<UserRole>) {
    super(data);
  }
}
```

<hr>

### Mixins:

Read more on: https://loopback.io/doc/en/lb4/Mixin.html

#### These Mixins are useful to define models

1.  Timezone Mixin (`TzMixin`) has 2 properties:

- This mixin will include 2 properties is create_adt, modified_at as default
- You can pass, your model to extends 2 those properties from TZMixin

2. Text-Search Mixin (`TextSearchMixin`) has 1 properties:

- textSearch?: string

```ts
const TextSearchMixin = <E extends MixinTarget<Entity>>(superClass: E) => {
  class Mixed extends superClass {
    @property({
      type: 'string',
      hidden: true,
      postgresql: {
        columnName: 'text_search',
        dataType: 'text',
      },
    })
    textSearch?: string;
  }
  return Mixed;
};
```

3. Principal Mixin (`PrincipalMixin`) has 2 properties:

- `principalType`?: string -> the parent you will refer
- `principalId`?: IdType ->the parent id of the table you extends

```ts
// Example:
class UserRole extends PrincipalMixin(BaseTzEntity, 'Account', 'number') {
  @belongsTo(
    () => User,
    { keyFrom: 'userId' },
    {
      postgresql: {
        columnName: 'user_id',
      },
    },
  )
  userId: NumberIdType;

  constructor(data?: Partial<UserRole>) {
    super(data);
  }
}
```

The result of migrate this model will be:

Table: `UserRole`
id | create_at | modified_at | principle_type | principle_id | user_id
--- | --- | --- | --- |--- |---
1|2023-12-15 08:50:49.019000 +00:00|2023-12-15 10:44:25.348000 +00:00|Role|35|2

Description:

- UserRole id 1 we have a principle type is `Role` that means we have the link from `UserRole` -> `Role` and the `role_id` is 35 for `user_id`: 2

4. User audit Mixin (`UserAuditMixin`) :
5. Date type Mixin (`DataTypeMixin`) has properties:

- tValue?: string
- nValue?: number
- jValue?: any --> property type `object`
- bValue?: number[] --> property type `Buffer`
- dataType?: string

```ts
const DataTypeMixin = <E extends MixinTarget<Entity>>(superClass: E) => {
  class Mixed extends superClass {
    @property({
      type: 'string',
      postgresql: {
        columnName: 't_value',
        dataType: 'text',
      },
    })
    tValue?: string;

    @property({
      type: 'number',
      postgresql: { columnName: 'n_value' },
    })
    nValue?: number;

    @property({
      type: 'object',
      postgresql: {
        columnName: 'j_value',
        dataType: 'jsonb',
      },
    })
    jValue?: any;

    @property({
      type: 'buffer',
      postgresql: {
        columnName: 'b_value',
        dataType: 'bytea',
      },
    })
    bValue?: number[];

    @property({
      type: 'string',
      postgresql: {
        columnName: 'data_type',
        dataType: 'text',
      },
    })
    dataType?: string;
  }

  return Mixed;
};
```
