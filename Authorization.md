## Authorize and generating permissions:

1. We use `Casbin` for authorization, and we have model format for casbin to handle `Authorize`

Read more: [Casbin](https://casbin.org/docs/get-started)

2. In `AuthorizeComponent` will check the permission of `user/role` in `ViewAuthorityPolicy` table that user has permission or not to make decision to access API

3. We must generate permissions first, then we have class `GeneratePermissionService` to generate automatically permission for all controller you export in path `controllers/index.ts`(\*).

Visual (\*) for the path is mentioned:

```
.
└── .src
    └── controllers
        └── index.ts
        └── user.controller.ts
        └── ...
```

Note:

> 1. Inside `index.ts` you should export all your controller you need to generate permission, which will be store in table `Permission` in `PostgreSQL`
> 2. Then when you create a record in table `PermissionMapping` we need insert `permission_id` + `role_id` + effect `(allow or deny)`, that when we query table `ViewAuthorityPolicy` we will have the policy for `role_id` & `permission_id` will be accessed api which is the methods in your controllers

#### Usage of GeneratePermissionService:

1. We have a class utility for generate permission base on controllers which own many methods inside, methods are extends from base controller of Infra also

2. You can extends the class `GeneratePermissionService` to custom your rule also

Step 1: Write a migratePermission file by your own
Step 2: Write a script for generate permission in package.json

```ts
// STEP 1 >>>> example we create file migrate-permission.ts
// In migrate-permission.ts
import { GeneratePermissionService } from '@lb/infra';
import * as ControllerClasses from './your-controller-path';
import { Application } from './your-path-point-to-your-application';

const migratePermissions = async () => {
  try {
    // your application
    const app = new Application();
    await app.boot();

    const generatePermissionService = new GeneratePermissionService();

    // your permission repository
    const permissionRepository = app.getSync<PermissionRepository>('repositories.PermissionRepository');
    await generatePermissionService.startMigration({ permissionRepository, controllers: ControllerClasses as any });

    process.exit(0);
  } catch (e) {
    console.error('Cannot migrate controllers: ', e);
    process.exit(1);
  }
};

migratePermissions();

// STEP 2 >>>>
// In file -> package.json add script for migrate-permission
// Here is the example, you can rename your script freely:

// "migrate-permission": "npm run build && node --trace-warnings -r dotenv-flow/config ./dist/migrate-permission",
// "generatePermission:production": "NODE_ENV=production RUN_MODE=migrate-permission npm run migrate-permission",
// "generatePermission:dev": "NODE_ENV=development RUN_MODE=migrate-permission npm run migrate-permission",
// "generatePermission:local": "NODE_ENV=local RUN_MODE=migrate-permission npm run migrate-permission",
```

Note:
The script migrate permission have to point to the file you create to generate permission

> "migrate-permission": "npm run build && node --trace-warnings -r dotenv-flow/config ./dist/your-migrate-permission-file",

When you create new APIs that we will run the script and repeat this process when you create new APIs:
Eg:
The script: `yarn generatePermission:local` -> migrate for local database

### Customize generatePermissions:

You can also extends to custom your logic about generate permissions

```mermaid
classDiagram

 class GeneratePermissionService {
        +getMethodsClass(controllerPrototype: object)
        +async generateParentPermissions(opts)
        +generatePermissions(opts)
        +generatePermissionBaseInherit(opts)
        +generatePermissionRecords(opts)
        +updatePermissionByChangeMethodName(permissionSubject: string, allPermissionDecoratorData: object, permissionRepository: PermissionRepository)
        +startMigration(opts)
    }
```

Description:

1. getMethodsClass: get all methods in a class.
2. generateParentPermissions: generate permission for parent permissions.
3. generatePermissionBaseInherit: generate permission for base on controller extends parent class to get suitable methods that avoid redundant generate.
4. generatePermissionRecords: generate permission for permissions records which finally insert to table `Permission` return `IPermission[]`.
5. updatePermissionByChangeMethodName: update the permission base on `@permission` .
6. startMigration: start migration process which run all methods above.

Eg:

```ts
// In my migrate-permission file

// import things ......
class CustomGeneratePermission extends GeneratePermissionService {
  generatePermissionBaseInherit = (opts: {
    methodsParentsMethods: string[];
    methodsChildClass: string[];
    parentPermission: Permission;
    allPermissionDecoratorData: MetadataMap<unknown> | object;
    parentClassConstructorName?: string;
  }) => {
    const {
      methodsChildClass,
      methodsParentsMethods,
      parentPermission,
      allPermissionDecoratorData,
      parentClassConstructorName,
    } = opts ?? {};

    const defaultPermissions = [
      'count',
      'create',
      'find',
      'findOne',
      'findById',
      'replaceById',
      'updateById',
      'deleteById',
      'updateAll',
    ];

    // Controller not extended from any class
    if (methodsParentsMethods.includes('__proto__')) {
      return this.generatePermissions({
        methods: methodsChildClass,
        permissionSubject: parentPermission.subject,
        parentId: parentPermission.id,
        allPermissionDecoratorData,
      });
    }

    // Controller is extended from Mixin(CrudController)
    if (parentClassConstructorName?.match(/mixin/gim)) {
      return this.generatePermissions({
        methods: union(defaultPermissions, methodsParentsMethods, methodsChildClass),
        permissionSubject: parentPermission.subject,
        parentId: parentPermission.id,
        allPermissionDecoratorData,
      });
    }

    // Controller is extended from CrudController
    return this.generatePermissions({
      methods: union(defaultPermissions, methodsChildClass),
      permissionSubject: parentPermission.subject,
      parentId: parentPermission.id,
      allPermissionDecoratorData,
    });
  };
}

const migratePermissions = async () => {
  try {
    // your application
    const app = new Application();
    await app.boot();

    const generatePermissionService = new CustomGeneratePermission();

    // your permission repository
    const permissionRepository = app.getSync<PermissionRepository>('repositories.PermissionRepository');

    await generatePermissionService.startMigration({ permissionRepository, controllers: ControllerClasses as any });

    process.exit(0);
  } catch (e) {
    console.error('Cannot migrate controllers: ', e);
    process.exit(1);
  }
};

migratePermissions();
```

#### Permission decorator

1. When we finish the step to generate permissions and assign permission to role

2. We have the problem that when a developer change the name of the method in some controllers that we will have the problem to access api because the change of name that is a permission also

3. Solve the problem, we have a custom decorator for a permission: `@permission`

##### Usage:

We have this controller and we have the api `download` which will do something, we develop it at time number (1)

```ts
Class MyController {
    @get('download', {
      responses: {
        '200': {
          description: `Get download data`,
          content: { 'application/json': {} },
        },
      },
    })
    async downloadData() {
      // Do somthing
    }
  }

}

```

1. At time number (2), some develop will change the method `downloadData` to `exportExcelFile`,
2. Then we generate permission by the script we set-up before, that will create new record
3. Then some role which have the permission downloadData cannot access any permission `downloadData`

Solve this problem, we use `@permission`:

```ts
Class MyController {
    @get('download', {
      responses: {
        '200': {
          content: { 'application/json': {} },
        },
      },
    })
    @permission({ idx: 1 })
    async downloadData() {
      // Do somthing
    }
  }

  @get('', {
      responses: {
        '200': {
          description: `Get download data`,
          content: { 'application/json': {} },
        },
      },
    })
    @permission({ idx: 2 })
    async getData() {
      // Do somthing
    }
  }

}

```

1. This decorator will help us identify that is the method we had create if we change the method name,

2. Inside table `Permission` will be replaced the old name to the new one, and `{idx: 1}` which will be stored in column `details` of table `Permission` to compare the new one with old one