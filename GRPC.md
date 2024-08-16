## This component's based on [@grpc/grpc-js](https://www.npmjs.com/package/@grpc/grpc-js) library!

### Example proto file

Proto file: `accounts.proto`

```proto
syntax = "proto3";

service AccountService {
  rpc find (AccountNumberRequest) returns (Account) {}
}

message AccountNumberRequest {
  string accountNumber = 1;
}

message Account {
  string accountNumber = 1;
  string status = 3;
}
```

Generate `.ts` file with `protoc`

Required: `protoc-gen-ts` [protoc-gen-ts Reference](https://www.npmjs.com/package/protoc-gen-ts?activeTab=readme) is installed. Simply run `npm install -g protoc-gen-ts`

Run following command to generate `acccounts.ts` file

```sh
protoc --ts_opt=unary_rpc_promise=true -I=<in_folder> --ts_out=<out_folder> accounts.proto
```

### 1. GRPC Server

Define GRPC Controller

```ts
import {
  Account,
  AccountNumberRequest,
} from "@/models/protos/generated/accounts";
import { BaseGrpcController, grpcMethod, sleep } from "@tanphat199/lb-infra";

export class GrpcAccountController extends BaseGrpcController {
  // inject required services/repositories here
  constructor() {
    super({ scope: GrpcAccountController.name });
  }

  @grpcMethod({ proto: "accounts.proto", service: "AccountService" })
  async find(opts: AccountNumberRequest): Promise<Account> {
    await sleep(2000);
    return new Account({
      status: "ok",
      accountNumber: opts.accountNumber,
    });
  }
}
```

Note:

> All methods in grpc controller must be decorated with @grpcMethod({ proto: "<proto_file>", service: "<service_name>" })
> [GRPC server options](https://github.com/phatnt199/lb-infra/blob/main/src/components/grpc/common/types.ts#L16)

Define `GrpcServerComponent` in application

```ts
class MyApplication extends DefaultRestApplication {
  ...

  configureGrpc() {
    this.bind<IGrpcServerOptions>(GrpcServerKeys.GRPC_OPTIONS).to({
      identifier: '<unique_identifier>',
      protoFolder: '<proto_folder>',
      address: '<server_host>:<server_port>',
    });

    this.grpcController(GrpcAccountController);

    this.component(GrpcServerComponent);
  }

  preConfigure() {
    ...

    // GRPC
    this.configureGrpc();
  }

  ...
}

```

### 2. GRPC Client

#### 2.1 Using with original GrpcClient

```ts
import * as grpc from "@grpc/grpc-js";
import { GrpcClient } from "@tanphat199/lb-infra";
import {
  AccountNumberRequest,
  AccountServiceClient,
} from "./models/protos/generated/accounts";

export default () => {
  const accountServiceClient = GrpcClient.fromServiceClient({
    serviceClass: AccountServiceClient,
    address: "<server_host>:<server_port>",
    credentials: grpc.credentials.createInsecure(),
    onClientReady: ({ client }) => {
      console.log("[onClientReady] Client: %s | READY", client);
    },
  });

  accountServiceClient.client
    .find(new AccountNumberRequest({ accountNumber: "1234" }))
    .then((rs) => {
      console.log(rs.toObject());
    })
    .catch((error) => {
      console.error(error);
    });
};
```

#### 2.2 Using with original GrpcRepository

Define GRPC Repository

```ts
import { AccountServiceClient } from "@/models/protos/generated/accounts";
import { GrpcDataSource, GrpcRepository } from "@tanphat199/lb-infra";
import * as grpc from "@grpc/grpc-js";

export class GrpcAccountRepository extends GrpcRepository<AccountServiceClient> {
  constructor() {
    const dataSource = new GrpcDataSource({
      dsConfig: {
        host: "127.0.0.1",
        port: 1199,
        credentials: grpc.credentials.createInsecure(),
        serviceClassResolver: () => AccountServiceClient,
      },
    });

    super({ scope: GrpcAccountRepository.name, dataSource });
  }
}
```

Declare GRPC Repository in application

```ts
class MyApplication extends DefaultRestApplication {
  ...

  configureRepositories() {
    this.repository(GrpcAccountRepository);
  }

  preConfigure() {
    ...

    // Repositories
    this.configureRepositories();
  }

  ...
}

```

Using GRPC Repository

```ts
import { AccountNumberRequest } from "@/models/protos/generated/accounts";
import { GrpcAccountRepository } from "@/repositories";
import { LifeCycleObserver, inject } from "@loopback/core";
import { BaseComponent } from "@tanphat199/lb-infra";

export class TestComponent extends BaseComponent implements LifeCycleObserver {
  constructor(
    @inject("repositories.GrpcAccountRepository")
    private grpcAccountRepository: GrpcAccountRepository,
  ) {
    super({ scope: TestComponent.name });
  }

  async init() {
    const rs = await this.grpcAccountRepository
      .getServiceClient() // NOTICE: all methods have to be called through service client
      .find(new AccountNumberRequest({ accountNumber: "1234" }));

    console.log(rs.toObject());
  }
}
```
