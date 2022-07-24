## Overview

A common scenario in worker applications or background tasks (or really any demon-style applications) is to call APIs using an OAuth token obtained via the client credentials flow.

The access tokens need to be cached (either locally or shared between multiple instances) and made available to the code calling the APIs. In case of expiration (or other token invalidation), a new access token needs to be requested.

The actual business code should not need to be aware of any of this.

### Registration

### Usage