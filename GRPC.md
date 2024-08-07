## This component's based on [@grpc/grpc-js](https://www.npmjs.com/package/@grpc/grpc-js) library!

#### Example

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

Required: `protoc-gen-ts` is installed

Link: https://www.npmjs.com/package/protoc-gen-ts?activeTab=readme

Run following command to generate `acccounts.ts` file

```sh
protoc --ts_opt=unary_rpc_promise=true -I=<in_folder> --ts_out=<out_folder> accounts.proto
```

Define GRPC Controller

```ts
import {
  Account,
  AccountNumberRequest,
} from "@/models/protos/generated/accounts";
import { BaseGrpcController, grpcMethod, sleep } from "@tanphat199/lb-infra";

export class GrpcAccountController extends BaseGrpcController {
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

#### Test GRPC Request

```ts
import * as grpc from "@grpc/grpc-js";
import * as grpcLoader from "@grpc/proto-loader";
import { join } from "path";

export default () => {
  const accountProto = grpcLoader.loadSync("<proto_folder>/accounts.proto");
  const accountDef = grpc.loadPackageDefinition(accountProto);

  const AccountService =
    accountDef.AccountService as grpc.ServiceClientConstructor;
  const client = new AccountService(
    "<server_host>:<server_port>",
    grpc.credentials.createInsecure(),
  );

  client.find({ accountNumber: "1234" }, (error: any, response: any) => {
    console.log(error, response);
  });
};
```
