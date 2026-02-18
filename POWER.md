---
name: "lambda-dotnet-coldstart-optimizer"
displayName: "Lambda .NET Cold Start Optimizer"
description: "Analyze and optimize AWS Lambda .NET function cold start performance using Native AOT compilation, CloudWatch metrics analysis, and automated configuration improvements."
keywords: ["lambda", "dotnet", "cold-start", "aot", "performance", "optimization", "serverless"]
author: "Ralph Waldenmaier"
---

# Lambda .NET Cold Start Optimizer

## Overview

This power helps you analyze and optimize cold start times for AWS Lambda functions written in .NET. Cold starts occur when Lambda initializes a new execution environment, and can significantly impact application performance and user experience.

Native Ahead-of-Time (AOT) compilation is a key optimization technique that compiles .NET code to native machine code at build time rather than using Just-in-Time (JIT) compilation at runtime. This eliminates JIT overhead and can reduce cold start times by up to 86% according to AWS benchmarks.

This power provides workflows to:
- Analyze current Lambda function configurations and cold start metrics
- Get optimization recommendations based on actual CloudWatch data
- Automatically configure .NET projects for Native AOT compilation
- Compare before/after performance metrics
- Audit all Lambda functions in your AWS account for optimization opportunities

## Onboarding

### Prerequisites

**AWS Environment:**
- AWS account with Lambda functions deployed
- AWS CLI configured with appropriate credentials
- CloudWatch Logs access for Lambda function metrics
- IAM permissions for Lambda:GetFunction, CloudWatch:GetMetricStatistics

**Development Environment:**
- .NET 8 SDK or later installed
- Docker installed and running (required for Native AOT compilation)
- Amazon.Lambda.Tools .NET Global Tools extension
- Amazon.Lambda.Templates NuGet package

### Installation

**Install .NET Lambda Tools:**
```bash
# Install Amazon.Lambda.Tools global tool
dotnet tool install -g Amazon.Lambda.Tools

# Install Lambda templates
dotnet new install Amazon.Lambda.Templates
```

**Verify Docker:**
```bash
# Ensure Docker is running
docker --version

# On Windows, ensure Docker is set to Linux containers
```

### Configuration

**AWS Credentials:**
Ensure your AWS credentials are configured. The power uses the amzn-mcp server which respects standard AWS credential configuration:
```bash
# Verify AWS configuration
aws configure list

# Or set environment variables
export AWS_PROFILE=your-profile
export AWS_REGION=us-east-1
```

**No additional configuration required** - the power works with your existing AWS setup and amzn-mcp server installation.

## Common Workflows

### Workflow 1: Analyze Lambda Function Cold Start Performance

**Goal:** Get detailed cold start metrics and configuration analysis for a specific Lambda function.

**Steps:**

1. **List your Lambda functions** to identify the function to analyze:
   ```
   Use awslabs.lambda-tool-mcp-server tools to list Lambda functions in your account
   ```

2. **Get function configuration** including runtime, memory, timeout, and architecture:
   ```
   Retrieve Lambda function configuration details
   ```

3. **Analyze CloudWatch metrics** for cold start duration:
   ```
   Query CloudWatch for InitDuration metrics over the past 7-14 days
   Look for patterns in cold start times
   ```

4. **Review current optimization status:**
   - Check if function uses .NET 8 runtime
   - Verify if Native AOT is already enabled
   - Analyze memory allocation (cold starts improve with higher memory)
   - Check architecture (arm64 vs x86_64)

**Example Analysis Output:**
```
Function: my-dotnet-api
Runtime: dotnet8
Memory: 512 MB
Architecture: x86_64
Average Cold Start: 2,847 ms
P95 Cold Start: 3,521 ms
Native AOT: Not enabled

Recommendations:
1. Enable Native AOT compilation (potential 86% improvement)
2. Consider increasing memory to 1024 MB
3. Evaluate arm64 architecture for cost savings
```

### Workflow 2: Enable Native AOT Compilation

**Goal:** Configure a .NET Lambda project to use Native AOT compilation and reduce cold start times.

**Steps:**

1. **Locate the Lambda function's .csproj file** in your workspace

2. **Verify .NET 8 SDK:**
   ```bash
   dotnet --version
   # Should be 8.0 or higher
   ```

3. **Update .csproj for Native AOT:**
   
   Add or modify these properties in your .csproj file:
   ```xml
   <PropertyGroup>
     <TargetFramework>net8.0</TargetFramework>
     <PublishAot>true</PublishAot>
     <StripSymbols>true</StripSymbols>
     <TrimMode>partial</TrimMode>
     <JsonSerializerIsReflectionEnabledByDefault>false</JsonSerializerIsReflectionEnabledByDefault>
   </PropertyGroup>
   ```

4. **Update Function.cs for source-generated serialization:**
   
   Replace reflection-based serialization with source generation:
   ```csharp
   using Amazon.Lambda.Core;
   using Amazon.Lambda.RuntimeSupport;
   using Amazon.Lambda.Serialization.SystemTextJson;
   using System.Text.Json.Serialization;

   namespace YourNamespace;

   public class Function
   {
       private static async Task Main()
       {
           Func<string, ILambdaContext, string> handler = FunctionHandler;
           await LambdaBootstrapBuilder.Create(handler, 
               new SourceGeneratorLambdaJsonSerializer<LambdaFunctionJsonSerializerContext>())
               .Build()
               .RunAsync();
       }

       public static string FunctionHandler(string input, ILambdaContext context)
       {
           return input.ToUpper();
       }
   }

   [JsonSerializable(typeof(string))]
   public partial class LambdaFunctionJsonSerializerContext : JsonSerializerContext
   {
   }
   ```

5. **Handle trimming warnings** (if any):
   
   Add TrimmerRootAssembly entries to .csproj for assemblies that generate warnings:
   ```xml
   <ItemGroup>
     <TrimmerRootAssembly Include="AWSSDK.Core" />
     <TrimmerRootAssembly Include="Amazon.Lambda.APIGatewayEvents" />
     <TrimmerRootAssembly Include="bootstrap" />
   </ItemGroup>
   ```

6. **Build and deploy with Native AOT:**
   ```bash
   # Ensure Docker is running
   dotnet lambda deploy-function
   ```

**Common Errors:**

- **Error: "Cross-OS native compilation is not supported"**
  - Cause: Outdated Amazon.Lambda.Tools version
  - Solution: Update to latest version: `dotnet tool update -g Amazon.Lambda.Tools`

- **Error: "Docker: image operating system 'linux' cannot be used"**
  - Cause: Docker configured for Windows containers
  - Solution: Switch Docker to Linux containers

- **Trim warnings during build**
  - Cause: Libraries using reflection that can't be determined at compile time
  - Solution: Add affected assemblies to TrimmerRootAssembly in .csproj

### Workflow 3: Compare Before/After Performance

**Goal:** Measure the impact of Native AOT optimization on cold start times.

**Steps:**

1. **Capture baseline metrics** before optimization:
   ```
   Query CloudWatch InitDuration metrics for the past 7 days
   Calculate average, P50, P95, and P99 cold start times
   ```

2. **Deploy optimized version** with Native AOT enabled

3. **Wait for sufficient data** (at least 24-48 hours with multiple cold starts)

4. **Capture post-optimization metrics:**
   ```
   Query CloudWatch InitDuration metrics after deployment
   Calculate same statistics (average, P50, P95, P99)
   ```

5. **Generate comparison report:**
   ```
   Before Native AOT:
   - Average: 2,847 ms
   - P95: 3,521 ms
   - P99: 4,102 ms

   After Native AOT:
   - Average: 398 ms (86% improvement)
   - P95: 512 ms (85% improvement)
   - P99: 687 ms (83% improvement)

   Package size: Reduced from 45 MB to 28 MB
   ```

### Workflow 4: Audit All Lambda Functions

**Goal:** Identify all .NET Lambda functions in your account that could benefit from Native AOT optimization.

**Steps:**

1. **List all Lambda functions** in your AWS account

2. **Filter for .NET functions:**
   ```
   Identify functions using dotnet6, dotnet8 runtimes
   ```

3. **For each .NET function, check:**
   - Current runtime version (recommend .NET 8)
   - Average cold start duration from CloudWatch
   - Memory allocation
   - Invocation frequency (high-traffic functions benefit most)

4. **Generate optimization report:**
   ```
   Functions eligible for Native AOT optimization:
   
   1. api-gateway-handler
      Runtime: dotnet8
      Avg Cold Start: 2,341 ms
      Potential Improvement: ~2,000 ms
      Priority: High (1000+ invocations/day)
   
   2. event-processor
      Runtime: dotnet6
      Avg Cold Start: 1,892 ms
      Recommendation: Upgrade to dotnet8 + enable AOT
      Priority: Medium (100+ invocations/day)
   ```

5. **Prioritize optimization efforts** based on:
   - Invocation frequency (high-traffic = higher impact)
   - Current cold start duration (longer = more to gain)
   - Business criticality

## Troubleshooting

### MCP Server Connection Issues

**Problem:** amzn-mcp server won't connect or respond

**Symptoms:**
- Error: "MCP server not available"
- Tools not responding

**Solutions:**
1. Verify amzn-mcp is installed: Check `~/.kiro/settings/mcp.json`
2. Restart Kiro to reconnect MCP servers
3. Check AWS credentials are configured: `aws configure list`
4. Verify IAM permissions for Lambda and CloudWatch access

### Native AOT Compilation Errors

**Error: "Cross-OS native compilation is not supported"**

**Cause:** Outdated Amazon.Lambda.Tools version

**Solution:**
```bash
dotnet tool update -g Amazon.Lambda.Tools
```

**Error: "Docker: image operating system 'linux' cannot be used"**

**Cause:** Docker is configured to use Windows containers

**Solution:**
1. Right-click Docker Desktop system tray icon
2. Select "Switch to Linux containers"
3. Retry deployment

**Error: Trim warnings during build**

**Cause:** Libraries using runtime reflection that can't be determined at compile time

**Solution:**
Add the affected assemblies to your .csproj:
```xml
<ItemGroup>
  <TrimmerRootAssembly Include="AWSSDK.Core" />
  <TrimmerRootAssembly Include="AWSXRayRecorder.Core" />
  <TrimmerRootAssembly Include="Amazon.Lambda.APIGatewayEvents" />
</ItemGroup>
```

**Note:** When you receive a trim warning, the class generating the warning may be trying to access another class that can't be determined until runtime. Add that second class to TrimmerRootAssembly to avoid runtime errors.

### Runtime Errors After AOT Deployment

**Error: "Type not found" or "Method not found" at runtime**

**Cause:** Required types were trimmed out during AOT compilation

**Solutions:**
1. Add missing types to JsonSerializable attributes:
   ```csharp
   [JsonSerializable(typeof(YourInputType))]
   [JsonSerializable(typeof(YourOutputType))]
   [JsonSerializable(typeof(YourCustomType))]
   public partial class LambdaFunctionJsonSerializerContext : JsonSerializerContext
   {
   }
   ```

2. Add assemblies to TrimmerRootAssembly in .csproj

3. Test thoroughly in a non-production environment before deploying to production

### CloudWatch Metrics Not Available

**Problem:** Can't retrieve cold start metrics from CloudWatch

**Cause:** Insufficient data or incorrect time range

**Solutions:**
1. Ensure Lambda function has been invoked recently (within query time range)
2. Extend time range to 14-30 days for low-traffic functions
3. Verify CloudWatch Logs are enabled for the function
4. Check IAM permissions include `cloudwatch:GetMetricStatistics`

## Best Practices

**Native AOT Optimization:**
- Always test Native AOT builds in a non-production environment first
- Use .NET 8 runtime for best AOT support and trimming improvements
- Include all input/output types in JsonSerializable attributes
- Monitor for trim warnings and address them before deployment
- Test with realistic payloads to catch runtime serialization issues

**Performance Optimization:**
- Increase memory allocation (cold starts improve with higher memory, up to 1024 MB)
- Consider arm64 architecture for 20% better price-performance
- Use provisioned concurrency for latency-critical functions (eliminates cold starts entirely)
- Minimize package size by removing unused dependencies
- Use Lambda SnapStart for .NET (when available) for additional cold start reduction

**Monitoring and Measurement:**
- Always capture baseline metrics before optimization
- Wait 24-48 hours after deployment for sufficient data
- Monitor P95 and P99 metrics, not just averages
- Track both cold start duration and package size
- Set up CloudWatch alarms for cold start duration thresholds

**Development Workflow:**
- Keep Docker running during development for AOT builds
- Use `dotnet lambda invoke-function` for quick testing
- Maintain separate development and production configurations
- Document any TrimmerRootAssembly additions for team awareness
- Version control .csproj changes for AOT configuration

**Prioritization:**
- Focus on high-traffic functions first (biggest impact)
- Optimize user-facing APIs before background processors
- Consider business criticality when prioritizing
- Balance optimization effort with expected benefit

## Configuration

**Environment Variables:**

The power uses the amzn-mcp server which respects standard AWS environment variables:
- `AWS_PROFILE`: AWS credential profile to use (optional)
- `AWS_REGION`: AWS region for Lambda and CloudWatch queries (optional, defaults to configured region)

**Setup:**

No additional configuration required beyond standard AWS CLI setup. The power works with your existing AWS credentials and amzn-mcp server installation.

## MCP Config Placeholders

**IMPORTANT:** Before using this power, replace the following placeholder in `mcp.json` with your actual value:

- **`PLACEHOLDER_AMZN_MCP_PATH`**: Path to your amzn-mcp executable.
  - **How to get it:** 
    1. Check your existing mcp.json configuration at `~/.kiro/settings/mcp.json`
    2. Look for the "awslabs.lambda-tool-mcp-server" server configuration
    3. Copy the "command" value 
    4. Replace `PLACEHOLDER_AMZN_MCP_PATH` with this path

**After replacing the placeholder, your mcp.json should look like:**
```json
{
  "mcpServers": {
    "awslabs.lambda-tool-mcp-server": {
      "command": "uvx",
      "args": ["awslabs.lambda-tool-mcp-server@latest"],
      "env": {
        "AWS_PROFILE": "${AWS_PROFILE}",
        "AWS_REGION": "us-east-1",        
      }
    }   
  }
}
```

---

**Package:** awslabs.lambda-tool-mcp-server 
**MCP Server:** awslabs.lambda-tool-mcp-server
