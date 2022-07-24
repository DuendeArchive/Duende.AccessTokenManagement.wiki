## Overview
A common scenario in worker applications or background tasks (or really any demon-style applications) is to call APIs using an OAuth token obtained via the client credentials flow.

The access tokens need to be cached (either locally or shared between multiple instances) and made available to the code calling the APIs. In case of expiration (or other token invalidation), a new access token needs to be requested.

The actual business code should not need to be aware of any of this.

The following snippets are from the `Worker` project that can be found in the samples folder.

### Setup
Start by adding a reference to the `Duende.AccessTokenManagement` Nuget package to your application.

You can add the necessary services to the DI system by calling `services.AddClientCredentialsTokenManagement()`. After that you can add one or more named client definition by calling `AddClient`.

```cs
services.AddClientCredentialsTokenManagement()
    .AddClient("catalog.client", client =>
    {
        client.TokenEndpoint = "https://demo.duendesoftware.com/connect/token";

        client.ClientId = "6f59b670-990f-4ef7-856f-0dd584ed1fac";
        client.ClientSecret = "d0c17c6a-ba47-4654-a874-f6d576cdf799";

        client.Scope = "catalog inventory";
    })
    .AddClient("invoice.client", client =>
    {
        client.TokenEndpoint = "https://demo.duendesoftware.com/connect/token";

        client.ClientId = "ff8ac57f-5ade-47f1-b8cd-4c2424672351";
        client.ClientSecret = "4dbbf8ec-d62a-4639-b0db-aa5357a0cf46";

        client.Scope = "invoice customers";
    });
```

#### HTTP Client Factory
You can register HTTP clients with the factory that will automatically use the above client definitions to request and use access tokens.

The following code registers an HTTP client called `invoices` to automatically use the `invoice.client` definition:

```cs
services.AddClientCredentialsHttpClient("invoices", "invoice.client", client =>
{
    client.BaseAddress = new Uri("https://apis.mycompanym.com/invoice/");
});
```

You can also register a token client definition with a typed HTTP client factory client, e.g.:

```cs
services.AddHttpClient<CatalogClient>(client =>
    {
        client.BaseAddress = new Uri("https://apis.mycompanym.com/catalog/");
    })
    .AddClientCredentialsTokenHandler("catalog.client");
```

### Usage