### Crash Report
##### How to use
[Configure options](https://github.com/phatnt199/node-infra/blob/main/src/components/crash-report/common/types.ts#L28)
```ts
class MyApplication extends DefaultRestApplication {
  ...
  postConfigure(): void {
    ...
    this.bind(CrashReportKeys.REPORT_PROVIDERS).to([{
      identifier: CrashReportProviderKeys.MT_PROVIDER,
      options: {
        projectId: <YOUR_PROJECT_ID>,
        publicKey: <YOUR_PUBLIC_KEY>,
        environment: <YOUR_ENVIRONMENT>,
      }
    }])
    this.component(CrashReportComponent);
    ...
  }
  ...
}
```
