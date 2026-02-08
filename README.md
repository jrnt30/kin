# kin

A friendly CLI for working with AWS Kinesis Data Streams.

## Overview

The primary motivation for Kin is the need to pull records from a Kinesis stream, parse them as JSON, and output them in a way that integrates cleanly with other tools like [jq](https://github.com/stedolan/jq).

Kin provides a simple, pipe-friendly interface for common Kinesis operations without the overhead of fancy formatting that can interfere with downstream processing.

## Features

- 🚀 **Fast and lightweight** - Built with Go for performance
- 📝 **JSON-first** - Automatic JSON parsing with base64 fallback
- 🔧 **Tool-friendly** - Clean output designed for piping to other tools
- ⚡ **Real-time streaming** - Tail streams with minimal latency
- 🎯 **Flexible filtering** - Target specific shards or consume from all

## Installation

### From Source

```bash
git clone https://github.com/your-username/kin.git
cd kin
go build -o kin main.go
```

### Prerequisites

- Go 1.16 or later
- AWS credentials configured (via AWS CLI, environment variables, or IAM roles)

## Usage

### List Streams

List all available Kinesis streams in your AWS account:

```bash
kin list-streams
# or use the alias
kin ls
```

### List Shards

List all shards for a specific stream:

```bash
kin list-shards --stream-name my-stream
# or use the short flag
kin list-shards -n my-stream
```

The output is JSON formatted, making it easy to process with jq:

```bash
kin list-shards -n my-stream | jq '.ShardId'
```

### Tail Records

Continuously read records from a Kinesis stream:

```bash
# Tail all shards in a stream
kin tail --stream-name my-stream

# Tail a specific shard
kin tail --stream-name my-stream --shard shardId-000000000000

# Start from a specific timestamp
kin tail -n my-stream --timestamp 2021-09-10T11:12:13Z

# Start from a relative time (1 hour ago)
kin tail -n my-stream --from 1h
```

#### Output Format

Each record is output as a JSON object with the following structure:

```json
{
  "ShardId": "shardId-000000000000",
  "PartitionKey": "user-123",
  "SequenceNumber": "49590338271490256608559692538361571095921575989136588610",
  "ApproximateArrivalTimestamp": "2021-09-10T12:34:56Z",
  "EncryptionType": "NONE",
  "Data": {
    "userId": "123",
    "action": "click",
    "timestamp": "2021-09-10T12:34:56Z"
  }
}
```

If the record data cannot be parsed as JSON, it will be returned as a base64-encoded byte array in the `Data` field.

#### Integration with jq

Extract just the data payload:

```bash
kin tail -n my-stream | jq '.Data'
```

Filter records by a specific field:

```bash
kin tail -n my-stream | jq 'select(.Data.userId == "123")'
```

Transform and process records:

```bash
kin tail -n my-stream | jq '.Data | {user: .userId, event: .action}'
```

## AWS Configuration

Kin uses the standard AWS SDK for Go v2, which supports multiple credential sources:

1. **Environment variables**: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`
2. **AWS credentials file**: `~/.aws/credentials`
3. **IAM roles** (when running on EC2, Lambda, etc.)
4. **AWS CLI profiles**

Ensure your credentials have the necessary Kinesis permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kinesis:ListStreams",
        "kinesis:ListShards", 
        "kinesis:GetShardIterator",
        "kinesis:GetRecords"
      ],
      "Resource": "*"
    }
  ]
}
```

## Examples

### Monitor user activity events

```bash
# Tail user events and extract just click events
kin tail -n user-events | jq 'select(.Data.action == "click") | .Data'

# Count events by user in real-time  
kin tail -n user-events | jq -r '.Data.userId' | sort | uniq -c
```

### Debug stream processing

```bash
# Check the latest records from the past hour
kin tail -n my-stream --from 1h | head -10

# Monitor a specific shard for issues
kin tail -n my-stream -s shardId-000000000001 | jq '.Data.errorCode // empty'
```

## Command Reference

### Global Options

All commands support standard AWS SDK environment variables and credential configurations.

### `list-streams` (alias: `ls`)

List all Kinesis streams.

**Usage:** `kin list-streams`

### `list-shards` (alias: `lss`)

List shards for a specific stream.

**Usage:** `kin list-shards --stream-name STREAM_NAME`

**Options:**
- `-n, --stream-name`: Stream name (required)

### `tail`

Continuously read records from a stream.

**Usage:** `kin tail --stream-name STREAM_NAME [OPTIONS]`

**Options:**
- `-n, --stream-name`: Stream name (required)
- `-s, --shard`: Shard ID to tail (optional, defaults to all shards)
- `-t, --timestamp`: Start timestamp in RFC3339 format (e.g., 2021-09-10T11:12:13Z)
- `--from`: Start from duration ago (e.g., 1h, 30m, 24h)

## Related Work

- [dinsaw/kines](https://github.com/dinsaw/kines) - A Python implementation with similar goals, but includes ASCII art formatting that can interfere with downstream processing.
- [AWS CLI Kinesis commands](https://docs.aws.amazon.com/cli/latest/reference/kinesis/) - Official AWS CLI commands, but with more verbose output and complex JSON structures.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

[Include your license information here]