# Create a Client
`KuduClient.NewBuilder` takes a comma separated list of Kudu master addresses. The port defaults to 7051 if not supplied. When done configuring the builder, call `Build` to create a client. 
```csharp
KuduClient client = KuduClient.NewBuilder("localhost:7051,localhost:7151,localhost:7251")
    .Build();
```
> KuduClient is intended to be a singleton, and is optimized for heavy concurrent use. It is inefficient to create multiple clients per application.

## Authentication
Connecting to a secure Kudu cluster requires either Kerberos or token authentication. Tokens can only be obtained by clients that have already authenticated using Kerberos. Read more about Kudu security [here](https://kudu.apache.org/docs/security.html).

### Kerberos
The client will automatically select an appropriate Kerberos ticket from the cache and use it. The client will use an SPN in the format `kudu/{hostname}`, where hostname is the FQDN of the given master addresses, or in the case of tablet servers, the FQDN of the advertised address.

### Token
After authenticating to a secure cluster, the client will automatically request an authentication token from the Kudu master. This token can be exported, to allow an application without Kerberos credentials to connect to a secure cluster:
```csharp
ReadOnlyMemory<byte> token = await client.ExportAuthenticationCredentialsAsync();
```
Importing an authentication token:
```csharp
client.ImportAuthenticationCredentials(token);
```
Tokens last 7 days by default. A client's authentication token can be refreshed by importing a new token with `ImportAuthenticationCredentials`.