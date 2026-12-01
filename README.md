# ScipioS3Storage

[Scipio](https://github.com/giginet/Scipio) cache storage backend for AWS S3.

## Swift macro artifacts

`S3Storage` can cache compiler plugin directories through Scipio's `MacroPluginsCacheStorage` interface. Both macro artifacts and XCFrameworks use `<prefix>/<target>/<checksum>.aar`. The macro cache key includes its artifact kind, so macro and framework checksums remain distinct even for the same target name. Existing XCFramework keys are unchanged. The archive contains the executable and its support files, including executable permissions.

Invalid artifacts are marked as unavailable by the storage instance without deleting the remote object. An instance that also acts as a producer can upload a rebuilt artifact and clear its marker. Public URL consumers remain read-only, and invalidation markers are not shared between instances.

Swift macro artifact caching requires [Scipio 0.35.0](https://github.com/giginet/Scipio/releases/tag/0.35.0) or later.

### Separate consumer and producer instances

When using separate public consumer and authenticated producer instances, configure the authenticated storage with both `.consumer` and `.producer`. This lets it independently read and validate existing artifacts, then replace invalid objects after rebuilding. A producer-only instance does not validate existing objects and cannot repair an object rejected by another instance.

For `publicStorage` and `authenticatedStorage` configured for the same bucket and prefix, use:

```swift
let cachePolicies: [Runner.Options.FrameworkCachePolicy] = [
    .init(storage: publicStorage, actors: [.consumer]),
    .init(storage: authenticatedStorage, actors: [.consumer, .producer]),
]
```

## Usage

`scipio` CLI doesn't provide a way to set custom cache storage backend.

You have to prepare build script using `ScipioKit`.

```swift
import ScipioKit
import ScipioS3Storage

// Define S3 Storage settings
let config = AuthorizedConfiguration(
    bucket: "my-bucket",
    region: "ap-northeast-1",
    accessKeyID: "AWS_ACCESS_KEY_ID",
    secretAccessKey: "AWS_SECRET_ACCESS_KEY"
)

// Instantiate S3Storage
let s3Storage = try S3Storage(config: .authorized(config))

// Define Scipio Runner options
let options = Runner.Options(
    baseBuildOptions: .init(
        buildConfiguration: .release,
        isSimulatorSupported: false,
        isDebugSymbolsEmbedded: false,
        frameworkType: .static,
        extraBuildParameters: nil,
        enableLibraryEvolution: false
    ),
    buildOptionsMatrix: [:],
    cacheMode: .storage(s3Storage, [.consumer, .producer]),
    overwrite: true,
    verbose: verbose
)

// Create Scipio Runner in Prepare mode
let runner = Runner(
    mode: .prepareDependencies,
    options: options
)

// Run for your package description
try await runner.run(
    packageDirectory: packagePath,
    frameworkOutputDir: .default
)
```

### Authorization Mode

`S3Storage` have two authorization modes.

`.authorized` requires AWS credential to upload/download build artifacts. 
It's good for both cache producer and consumer.

Using `.usePublicURL` mode, S3 client attempt to fetch build artifacts from Public URL.
It doesn't need any authentication. It's good for cache consumers.
In this mode, client can't upload artifacts. So it must not become producers.

If you want to use non-authenticated mode, you have to upload artifacts from producers with `shoudPublishObject` option.
This option indicates ACL to be `publicRead`. It means all artifacts will become public.

```swift
let producerConfig = S3StorageConfig(
    authenticationMode: .authorized(
        accessKeyID: "AWS_ACCESS_KEY_ID", 
        secretAccessKey: "AWS_SECRET_ACCESS_KEY"
    ),
    bucket: "my-bucket",
    region: "ap-northeast-1",
    endpoint: URL(string: "https://my-s3-bucket.com")!,
    shouldPublishObject: true
)

let consumerConfig = S3StorageConfig(
    authenticationMode: .usePublicURL,
    bucket: "my-bucket",
    region: "ap-northeast-1",
    endpoint: URL(string: "https://my-s3-bucket.com")!
)
```
