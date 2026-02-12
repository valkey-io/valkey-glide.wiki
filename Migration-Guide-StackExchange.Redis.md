⚠️ ATTENTION: This wiki is being deprecated. For the latest version, please visit our new site at [glide.valkey.io](https://glide.valkey.io/).
To maintainers, please make contribution the new site.

# Migration Guide: StackExchange.Redis to Valkey Glide 

# DRAFT

## Overview

The Valkey.Glide C# library is designed to be generally compatible with the popular StackExchange.Redis library v2.8.58, making migration straightforward for developers. This guide will help you quickly transition your existing Redis applications to use Valkey with minimal code changes.

Valkey.Glide maintains similar APIs and patterns to StackExchange.Redis, ensuring that your existing Redis knowledge and code patterns remain largely applicable. The primary differences lie in the namespace and package references rather than fundamental API changes. There will be a small set of differences in the final GA release which will be documented.

> [!IMPORTANT]
> Valkey.Glide C# wrapper is in a preview state and still has many features that remain to be implemented before GA. The guide currently references our anticipated state for the Preview release and will be updated again after the Preview release is officially out, and again after the GA release later this year.

## Migration Steps

Migrating from StackExchange.Redis to Valkey.Glide requires just two main steps:

### Step 1: Update Package References

Remove the `StackExchange.Redis` NuGet package and add the `Valkey.Glide` package to your project.

#### Using Package Manager Console:
```powershell
# Remove StackExchange.Redis
Uninstall-Package StackExchange.Redis

# Add Valkey.Glide
Install-Package Valkey.Glide
```

#### Using .NET CLI:
```bash
# Remove StackExchange.Redis
dotnet remove package StackExchange.Redis

# Add Valkey.Glide
dotnet add package Valkey.Glide
```

#### Using PackageReference in .csproj:
```xml
<!-- Remove this line -->
<!-- <PackageReference Include="StackExchange.Redis" Version="2.x.x" /> -->

<!-- Add this line -->
<PackageReference Include="Valkey.Glide" Version="1.x.x" />
```

### Step 2: Update Namespace References

Update all `StackExchange.Redis` namespace references to `Valkey.Glide` in your code.

#### Option A: Update Individual Files
Replace namespace imports in each file:

```csharp
// Before
using StackExchange.Redis;

// After
using Valkey.Glide;
```

#### Option B: Global Using Directive (Recommended)
For simplicity, add a global using directive to your `.csproj` file so you only need to make the change in one location:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <Using Include="Valkey.Glide" />
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="Valkey.Glide" Version="1.x.x" />
  </ItemGroup>

</Project>
```

With this approach, you won't need to add `using Valkey.Glide;` statements to individual files.

## Code Compatibility

Most of your existing StackExchange.Redis code should work with minimal or no changes after updating the namespace. Common patterns that remain compatible include:

### Connection Management
```csharp
// Connection string and basic setup remain the same
var connection = ConnectionMultiplexer.Connect("localhost:6379");
var database = connection.GetDatabase();
```

### Basic Operations
```csharp
// String operations
await database.StringSetAsync("key", "value");
var value = await database.StringGetAsync("key");

// Hash operations
await database.HashSetAsync("hash:key", "field", "value");
var hashValue = await database.HashGetAsync("hash:key", "field");

// List operations
await database.ListLeftPushAsync("list:key", "item");
var item = await database.ListRightPopAsync("list:key");
```

### Advanced Features
```csharp
// Transactions
var transaction = database.CreateTransaction();
transaction.StringSetAsync("key1", "value1");
transaction.StringSetAsync("key2", "value2");
await transaction.ExecuteAsync();

// Batch operations
var batch = database.CreateBatch();
var task1 = batch.StringSetAsync("key1", "value1");
var task2 = batch.StringSetAsync("key2", "value2");
batch.Execute();
await Task.WhenAll(task1, task2);
```

## Configuration Considerations

### Connection Strings
Valkey.Glide uses the same connection string format as StackExchange.Redis, so your existing configuration should work without changes:

```csharp
var connectionString = "localhost:6379,abortConnect=false";
var connection = ConnectionMultiplexer.Connect(connectionString);
```

### Configuration Options
Most configuration options from StackExchange.Redis are supported in Valkey.Glide:

```csharp
var config = new ConfigurationOptions
{
    EndPoints = { "localhost:6379" },
    AbortOnConnectFail = false,
    ConnectTimeout = 5000,
    SyncTimeout = 5000
};
var connection = ConnectionMultiplexer.Connect(config);
```

## Testing Your Migration

After completing the migration steps:

1. **Build your project** to ensure there are no compilation errors
2. **Run your existing unit tests** to verify functionality
3. **Test key application flows** to ensure Redis operations work as expected
4. **Monitor performance** to confirm there are no unexpected changes

## Compatible Commands

The following commands are currently supported and grouped by command category <sup><a href="#footnote-1">1<a></sup>.

<details>
  <summary><strong>Connection Management</strong></summary>
  <ul>
    <li>ClientGetNameAsync</li>
    <li>ClientIdAsync</li>
  </ul>
</details>

<details>
  <summary><strong>Generic Commands — Base</strong></summary>
  <ul>
    <li>KeyDeleteAsync</li>
    <li>KeyUnlinkAsync</li>
    <li>KeyExistsAsync</li>
    <li>KeyExpireAsync</li>
    <li>KeyTimeToLiveAsync</li>
    <li>KeyTypeAsync</li>
    <li>KeyRenameAsync</li>
    <li>KeyRenameNXAsync</li>
    <li>KeyPersistAsync</li>
    <li>KeyDumpAsync</li>
    <li>KeyRestoreAsync</li>
    <li>KeyRestoreDateTimeAsync</li>
    <li>KeyTouchAsync</li>
    <li>KeyCopyAsync</li>
  </ul>
</details>

<details>
  <summary><strong>Generic Commands — Standalone</strong></summary>
  <ul>
    <li>CustomCommand</li>
    <li>Exec</li>
    <li>KeyMoveAsync</li>
    <li>KeyCopyAsync</li>
  </ul>
</details>

<details>
  <summary><strong>Generic Commands — Cluster</strong></summary>
  <ul>
    <li>CustomCommand</li>
    <li>Exec</li>
  </ul>
</details>

<details>
  <summary><strong>Hash Commands</strong></summary>
  <ul>
    <li>HashGetAsync</li>
    <li>HashGetAllAsync</li>
    <li>HashSetAsync</li>
    <li>HashDeleteAsync</li>
    <li>HashExistsAsync</li>
    <li>HashIncrementAsync</li>
    <li>HashKeysAsync</li>
    <li>HashLengthAsync</li>
    <li>HashScanAsync</li>
    <li>HashScanNoValuesAsync</li>
    <li>HashStringLengthAsync</li>
    <li>HashValuesAsync</li>
    <li>HashRandomFieldAsync</li>
    <li>HashRandomFieldsAsync</li>
    <li>HashRandomFieldsWithValuesAsync</li>
  </ul>
</details>

<details>
  <summary><strong>List Commands</strong></summary>
  <ul>
    <li>ListLeftPopAsync</li>
    <li>ListLeftPushAsync</li>
    <li>ListRightPushAsync</li>
    <li>ListRightPopAsync</li>
    <li>ListLengthAsync</li>
    <li>ListRemoveAsync</li>
    <li>ListTrimAsync</li>
    <li>ListRangeAsync</li>
    <li>ListGetByIndexAsync</li>
    <li>ListInsertAfterAsync</li>
    <li>ListInsertBeforeAsync</li>
    <li>ListMoveAsync</li>
    <li>ListPositionAsync</li>
    <li>ListPositionsAsync</li>
    <li>ListSetByIndexAsync</li>
    <li>ListBlockingLeftPopAsync</li>
    <li>ListBlockingRightPopAsync</li>
    <li>ListBlockingMoveAsync</li>
    <li>ListBlockingPopAsync</li>
  </ul>
</details>

<details>
  <summary><strong>Server Management</strong></summary>
  <ul>
    <li>Info</li>
    <li>EchoAsync</li>
    <li>PingAsync</li>
    <li>SelectAsync</li>
  </ul>
</details>

<details>
  <summary><strong>Set Commands</strong></summary>
  <ul>
    <li>SetAddAsync</li>
    <li>SetRemoveAsync</li>
    <li>SetMembersAsync</li>
    <li>SetLengthAsync</li>
    <li>SetIntersectionLengthAsync</li>
    <li>SetPopAsync</li>
    <li>SetUnionAsync</li>
    <li>SetIntersectAsync</li>
    <li>SetDifferenceAsync</li>
    <li>SetUnionStoreAsync</li>
    <li>SetIntersectStoreAsync</li>
    <li>SetDifferenceStoreAsync</li>
    <li>SetContainsAsync</li>
    <li>SetRandomMemberAsync</li>
    <li>SetRandomMembersAsync</li>
    <li>SetMoveAsync</li>
    <li>SetScanAsync</li>
  </ul>
</details>

<details>
  <summary><strong>Sorted Set Commands</strong></summary>
  <ul>
    <li>SortedSetAddAsync</li>
    <li>SortedSetRemoveAsync</li>
    <li>SortedSetLengthAsync</li>
    <li>SortedSetCardAsync</li>
    <li>SortedSetCountAsync</li>
    <li>SortedSetRangeByRankAsync</li>
    <li>SortedSetRangeByRankWithScoresAsync</li>
    <li>SortedSetRangeByScoreAsync</li>
    <li>SortedSetRangeByScoreWithScoresAsync</li>
    <li>SortedSetRangeByValueAsync</li>
    <li>SortedSetBlockingPopAsync</li>
    <li>SortedSetCombineAsync</li>
    <li>SortedSetCombineWithScoresAsync</li>
    <li>SortedSetCombineAndStoreAsync</li>
    <li>SortedSetIncrementAsync</li>
    <li>SortedSetIntersectionLengthAsync</li>
    <li>SortedSetLengthByValueAsync</li>
    <li>SortedSetPopAsync</li>
    <li>SortedSetRandomMemberAsync</li>
    <li>SortedSetRandomMembersAsync</li>
    <li>SortedSetRandomMembersWithScoresAsync</li>
    <li>SortedSetRangeAndStoreAsync</li>
    <li>SortedSetRankAsync</li>
    <li>SortedSetRemoveRangeByValueAsync</li>
    <li>SortedSetRemoveRangeByRankAsync</li>
    <li>SortedSetRemoveRangeByScoreAsync</li>
    <li>SortedSetScanAsync</li>
    <li>SortedSetScoreAsync</li>
    <li>SortedSetScoresAsync</li>
  </ul>
</details>

<details>
  <summary><strong>String Commands</strong></summary>
  <ul>
    <li>StringSetAsync</li>
    <li>StringGetAsync</li>
    <li>StringGetRangeAsync</li>
    <li>StringSetRangeAsync</li>
    <li>StringLengthAsync</li>
    <li>StringAppendAsync</li>
    <li>StringDecrementAsync</li>
    <li>StringIncrementAsync</li>
    <li>StringGetDeleteAsync</li>
    <li>StringGetSetExpiryAsync</li>
    <li>StringLongestCommonSubsequenceAsync</li>
    <li>StringLongestCommonSubsequenceLengthAsync</li>
    <li>StringLongestCommonSubsequenceWithMatchesAsync</li>
  </ul>
</details>

## Troubleshooting

### Common Issues

1. **Namespace not found**: Ensure you've properly updated package references and namespace imports
2. **Method not available**: Some advanced features might have slight API differences - consult the Valkey.Glide documentation
3. **Connection issues**: Verify your Valkey server is running and accessible

### Getting Help

- Check the [Valkey.Glide documentation](https://github.com/valkey-io/valkey-glide) for detailed API reference
- Review the [Valkey project documentation](https://valkey.io/) for server-specific information
- Compare with StackExchange.Redis patterns if you encounter unexpected behavior

## Conclusion

Migrating from StackExchange.Redis to Valkey.Glide is designed to be a straightforward process. The compatibility-focused design means you can leverage your existing Redis knowledge while benefiting from Valkey's improvements and features.

The two-step migration process (package update + namespace change) should handle the majority of use cases with minimal code changes required.

<!-- ---
## TODO:
* Describe which parameters are removed from configuration options and from connection string. List which new parameters added.

* SER automatically pipelines all async API, while GLIDE - don’t.

* Exception handling - exception mapping SER <-> GLIDE. TBD - do we need to rename our exceptions and/or change namespace? -->

---
<a name="footnote-1">1</a>: `CommandFlags` values other than `CommandFlags.None` are not currently supported and will throw an error if used.
