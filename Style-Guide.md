# Naming #

## General ##

- Use `Create`, `Get`, `Delete`, and `Update` for database-related operations. For other operations, use `Add`, `Get`, `Remove`, and `Modify`.
- For API-related entities, use the `Request` and `Response` suffixes in class names. For business entities, use the `Result` suffix.

    _ImageUploadResult_ — represents the result of an upload operation.  
    _ImageUploadResponse_ — represents the response from a controller action.


## Namespaces ##

- Use plural nouns for namespaces.
    ```csharp
    ❌ namespace Warp.WebApp.Services.User;
    ✔️ namespace Warp.WebApp.Services.Users;
    ```