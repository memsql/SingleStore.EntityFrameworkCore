# SingleStore.EntityFrameworkCore

`SingleStore.EntityFrameworkCore` is the Entity Framework Core provider for SingleStore. It uses [SingleStoreConnector](https://github.com/memsql/SingleStoreNETConnector) for high-performance database server communication.

## Schedule and Roadmap

Milestone | Status               | Release Date
----------|----------------------|-------------
10.0.0| released             | December 2026
 9.0.0| released             | April 2026
 8.0.3| released             | February 2026
 8.0.0| released             | July 2025
 7.0.1| released             | March 2025
 7.0.0| released             | November 2024
 6.0.2| general availability | April 2024
## Getting Started

### 1. Project Configuration

Ensure that your `.csproj` file contains the following reference:

```xml
<PackageReference Include="EntityFrameworkCore.SingleStore" Version="10.0.0" />
```

### 2. Services Configuration

Add `EntityFrameworkCore.SingleStore` to the services configuration in your the `Startup.cs` file of your ASP.NET Core project:

```c#
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        // Replace with your connection string.
        var connectionString = "server=localhost;user=root;password=1234;database=ef";

        // Replace 'YourDbContext' with the name of your own DbContext derived class.
        services.AddDbContext<YourDbContext>(
            dbContextOptions => dbContextOptions
                .UseSingleStore(connectionString)
                // The following three options help with debugging, but should
                // be changed or removed for production.
                .LogTo(Console.WriteLine, LogLevel.Information)
                .EnableSensitiveDataLogging()
                .EnableDetailedErrors()
        );
    }
}
```

View our [Configuration Options Wiki Page](https://github.com/memsql/SingleStore.EntityFrameworkCore/wiki/Configuration-Options) for a list of common options.

### 3. Sample Application

Check out our [Integration Tests](https://github.com/memsql/SingleStore.EntityFrameworkCore/tree/master/test/EFCore.SingleStore.IntegrationTests) for an example repository that includes an ASP.NET Core MVC Application.

There are also many complete and concise console application samples posted in the issue section (some of them can be found by searching for `Program.cs`).

### 4. Read the EF Core Documentation

Refer to Microsoft's [EF Core Documentation](https://docs.microsoft.com/en-us/ef/core/) for detailed instructions and examples on using EF Core.

## Scaffolding / Reverse Engineering

Use the [EF Core tools](https://docs.microsoft.com/en-us/ef/core/cli/dotnet) to execute scaffolding commands:

```
dotnet ef dbcontext scaffold "Server=localhost;User=root;Password=1234;Database=ef" "SingleStore.EntityFrameworkCore"
```

## Time zone handling
SingleStore does not support changing [`@@session.time_zone`](https://docs.singlestore.com/db/v9.0/user-and-cluster-administration/maintain-your-cluster/setting-the-time-zone/time-zone-engine-variables/) at runtime (it is a MySQL-compatibility variable and remains `SYSTEM`).

If you need `DateTimeOffset.LocalDateTime` translation, configure a session time zone offset in the provider:
```c#
optionsBuilder.UseSingleStore(cs, o => o.SessionTimeZone("-08:00"));
```
If not configured, the provider defaults to `+00:00` (UTC).

## Migration lock timeout
When applying EF Core migrations, the provider uses a migrations lock so that only one migrator proceeds at a time. You can configure how long commands involved in **acquiring** that lock are allowed to wait. The **default** is **three days**. This timeout applies while creating the lock table and while waiting to acquire the lock row. It does **not** limit how long the migration itself can run after the lock has been acquired.

Configure it through the SingleStore options builder:
```c#
optionsBuilder.UseSingleStore(
    connectionString,
    o => o.MigrationLockTimeout(TimeSpan.FromMinutes(10)));
```

The configured timeout must be greater than zero and cannot exceed `TimeSpan.FromSeconds(int.MaxValue)`. Internally, this option is stored through `WithMigrationLockTimeout(...)`, while the public configuration API is `MigrationLockTimeout(TimeSpan timeout)`.

## Release process

The `EntityFrameworkCore.SingleStore` release process is automated through GitHub Actions. See [Release Instructions](RELEASE.md) for instructions on publishing a new release.

## License

[MIT](https://github.com/memsql/SingleStore.EntityFrameworkCore/blob/master/LICENSE)
