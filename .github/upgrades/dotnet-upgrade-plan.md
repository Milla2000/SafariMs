# .NET 9.0 Upgrade Plan

## Execution Steps

Execute steps below sequentially one by one in the order they are listed.

1. Validate that a .NET 9.0 SDK required for this upgrade is installed on the machine and if not, help to get it installed.
2. Ensure that the SDK version specified in global.json files is compatible with the .NET 9.0 upgrade.
3. Upgrade SafariMessageBus\SafariMessageBus.csproj
4. Upgrade BookingService\BookingService.csproj
5. Upgrade HotelService\HotelService.csproj
6. Upgrade MailService\MailService.csproj
7. Upgrade TourService\TourService.csproj
8. Upgrade CouponService\CouponService.csproj
9. Upgrade AuthService\AuthService.csproj

## Settings

This section contains settings and data used by execution steps.

### Aggregate NuGet packages modifications across all projects

NuGet packages used across all selected projects or their dependencies that need version update in projects that reference them.

| Package Name                                      | Current Version | New Version | Description                              |
|:--------------------------------------------------|:---------------:|:-----------:|:-----------------------------------------|
| Microsoft.AspNetCore.Authentication.JwtBearer     | 7.0.0           | 9.0.11      | Recommended for .NET 9.0                 |
| Microsoft.AspNetCore.Identity.EntityFrameworkCore | 7.0.0           | 9.0.11      | Recommended for .NET 9.0                 |
| Microsoft.AspNetCore.OpenApi                      | 7.0.14          | 9.0.11      | Recommended for .NET 9.0                 |
| Microsoft.EntityFrameworkCore                     | 7.0.0           | 9.0.11      | Recommended for .NET 9.0                 |
| Microsoft.EntityFrameworkCore.SqlServer           | 7.0.0           | 9.0.11      | Recommended for .NET 9.0                 |
| Microsoft.EntityFrameworkCore.Tools               | 7.0.0           | 9.0.11      | Recommended for .NET 9.0                 |
| Microsoft.Extensions.Configuration.Json           | 8.0.0           | 9.0.11      | Recommended for .NET 9.0                 |
| Newtonsoft.Json                                   | 13.0.3          | 13.0.4      | Recommended for .NET 9.0                 |

### Project upgrade details

This section contains details about each project upgrade and modifications that need to be done in the project.

#### SafariMessageBus\SafariMessageBus.csproj modifications

Project properties changes:
  - Target framework should be changed from `net7.0` to `net9.0`

NuGet packages changes:
  - Microsoft.Extensions.Configuration.Json should be updated from `8.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Newtonsoft.Json should be updated from `13.0.3` to `13.0.4` (*recommended for .NET 9.0*)

#### BookingService\BookingService.csproj modifications

Project properties changes:
  - Target framework should be changed from `net7.0` to `net9.0`

NuGet packages changes:
  - Microsoft.AspNetCore.Authentication.JwtBearer should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.AspNetCore.Identity.EntityFrameworkCore should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.AspNetCore.OpenApi should be updated from `7.0.14` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore.SqlServer should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore.Tools should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Newtonsoft.Json should be updated from `13.0.3` to `13.0.4` (*recommended for .NET 9.0*)

#### HotelService\HotelService.csproj modifications

Project properties changes:
  - Target framework should be changed from `net7.0` to `net9.0`

NuGet packages changes:
  - Microsoft.AspNetCore.Authentication.JwtBearer should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.AspNetCore.Identity.EntityFrameworkCore should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.AspNetCore.OpenApi should be updated from `7.0.14` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore.SqlServer should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore.Tools should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Newtonsoft.Json should be updated from `13.0.3` to `13.0.4` (*recommended for .NET 9.0*)

#### MailService\MailService.csproj modifications

Project properties changes:
  - Target framework should be changed from `net7.0` to `net9.0`

NuGet packages changes:
  - Microsoft.AspNetCore.Authentication.JwtBearer should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.AspNetCore.Identity.EntityFrameworkCore should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.AspNetCore.OpenApi should be updated from `7.0.14` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore.SqlServer should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore.Tools should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Newtonsoft.Json should be updated from `13.0.3` to `13.0.4` (*recommended for .NET 9.0*)

#### TourService\TourService.csproj modifications

Project properties changes:
  - Target framework should be changed from `net7.0` to `net9.0`

NuGet packages changes:
  - Microsoft.AspNetCore.Authentication.JwtBearer should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.AspNetCore.Identity.EntityFrameworkCore should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.AspNetCore.OpenApi should be updated from `7.0.14` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore.SqlServer should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore.Tools should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)

#### CouponService\CouponService.csproj modifications

Project properties changes:
  - Target framework should be changed from `net7.0` to `net9.0`

NuGet packages changes:
  - Microsoft.AspNetCore.Authentication.JwtBearer should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.AspNetCore.Identity.EntityFrameworkCore should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.AspNetCore.OpenApi should be updated from `7.0.14` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore.SqlServer should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore.Tools should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)

#### AuthService\AuthService.csproj modifications

Project properties changes:
  - Target framework should be changed from `net7.0` to `net9.0`

NuGet packages changes:
  - Microsoft.AspNetCore.Authentication.JwtBearer should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.AspNetCore.Identity.EntityFrameworkCore should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.AspNetCore.OpenApi should be updated from `7.0.14` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore.SqlServer should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
  - Microsoft.EntityFrameworkCore.Tools should be updated from `7.0.0` to `9.0.11` (*recommended for .NET 9.0*)
