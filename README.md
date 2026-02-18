# Lambda .NET Cold Start Optimizer

A Kiro Power to analyze and optimize cold start times for AWS Lambda functions written in .NET using Native AOT compilation.

## What It Does

This power helps you reduce Lambda cold start times by up to 86% through Native Ahead-of-Time (AOT) compilation. It provides:

- **Performance Analysis**: Get detailed cold start metrics from CloudWatch
- **Optimization Recommendations**: Identify functions that would benefit from Native AOT
- **Automated Configuration**: Configure .NET projects for Native AOT compilation
- **Before/After Comparison**: Measure the impact of optimizations
- **Account-Wide Audit**: Find all .NET Lambda functions ready for optimization

## Quick Start

### Prerequisites

- AWS account with Lambda functions deployed
- AWS CLI configured with appropriate credentials
- .NET 8 SDK or later
- Docker installed and running
- Amazon.Lambda.Tools installed: `dotnet tool install -g Amazon.Lambda.Tools`

## Installation

### From GitHub

1. Open Kiro Powers UI (use command palette: "Open Powers Panel")
2. Click "Add Custom Power"
3. Select "GitHub Repository"
4. Enter: `https://github.com/wralph/lambda-dotnet-coldstart-optimizer`
5. Click "Add"

### Local Testing

1. Clone this repository
2. Open Kiro Powers UI
3. Click "Add Custom Power"
4. Select "Local Directory"
5. Enter the full path to the cloned directory
6. Click "Add"

### Configuration

Before using the power, update the AWS profile in `mcp.json`:

```json
{
  "env": {
    "AWS_PROFILE": "your-actual-aws-profile-name"
  }
}
```

### Basic Usage

**1. List your Lambda functions:**
```
List all my Lambda functions in eu-west-1
```

**2. Analyze a function:**
```
Analyze the cold start performance for my function "my-api-handler"
```

**3. Get optimization recommendations:**
```
What optimizations can I apply to reduce cold start times for "my-api-handler"?
```

**4. Configure for Native AOT:**
```
Configure my Lambda project at ./MyLambdaProject for Native AOT compilation
```

## Key Features

### Native AOT Compilation
- Eliminates JIT compilation overhead at runtime
- Reduces cold start times by 70-86%
- Decreases package size by 30-50%
- Provides more predictable performance

### CloudWatch Integration
- Analyzes InitDuration metrics
- Tracks cold start patterns over time
- Compares before/after performance
- Identifies optimization opportunities

### Automated Configuration
- Updates .csproj for Native AOT
- Configures source-generated serialization
- Handles trimming warnings
- Provides deployment guidance

## Common Workflows

### Analyze Function Performance
Get detailed metrics and configuration analysis for a specific Lambda function, including average cold start times, P95/P99 percentiles, and optimization recommendations.

### Enable Native AOT
Configure a .NET Lambda project to use Native AOT compilation by updating the .csproj file, implementing source-generated serialization, and handling trimming requirements.

### Compare Performance
Measure the impact of Native AOT optimization by capturing baseline metrics, deploying the optimized version, and generating a comparison report.

### Audit All Functions
Identify all .NET Lambda functions in your account that could benefit from Native AOT optimization, prioritized by invocation frequency and current cold start duration.

## Expected Results

**Typical improvements with Native AOT:**
- Cold start reduction: 70-86%
- Package size reduction: 30-50%
- More consistent performance
- Lower memory usage

**Example:**
```
Before Native AOT:
- Average cold start: 2,847 ms
- P95: 3,521 ms
- Package size: 45 MB

After Native AOT:
- Average cold start: 398 ms (86% improvement)
- P95: 512 ms (85% improvement)
- Package size: 28 MB (38% reduction)
```

## Requirements

**AWS Environment:**
- Lambda functions using .NET runtime
- CloudWatch Logs access
- IAM permissions for Lambda:GetFunction, CloudWatch:GetMetricStatistics

**Development Environment:**
- .NET 8 SDK or later
- Docker (for Native AOT compilation)
- Amazon.Lambda.Tools global tool
- Amazon.Lambda.Templates NuGet package

## Configuration

The power uses the amzn-mcp server which respects standard AWS environment variables:
- `AWS_PROFILE`: AWS credential profile to use
- `AWS_REGION`: AWS region for Lambda and CloudWatch queries

No additional configuration required beyond standard AWS CLI setup.

## Troubleshooting

**MCP Server Issues:**
- Verify amzn-mcp is configured in `~/.kiro/settings/mcp.json`
- Check AWS credentials: `aws configure list`
- Restart Kiro to reconnect MCP servers

**Native AOT Compilation Errors:**
- Update Amazon.Lambda.Tools: `dotnet tool update -g Amazon.Lambda.Tools`
- Ensure Docker is running and set to Linux containers
- Add trim warnings to TrimmerRootAssembly in .csproj

**No CloudWatch Metrics:**
- Ensure function has been invoked recently
- Extend time range for low-traffic functions
- Verify CloudWatch Logs are enabled

## Learn More

For detailed documentation, workflows, and troubleshooting, see [POWER.md](POWER.md).

## Support

This power is part of the Kiro Powers ecosystem. For issues or questions:
- Check the detailed documentation in POWER.md
- Review AWS Lambda Native AOT documentation
- Consult the .NET on AWS team resources
