# Docsie Razor Pages Sample

Simple ASP.NET Core Razor Pages example showing how to embed Docsie documentation.

**Note:** This is a Razor Pages example (server-side rendering), NOT Blazor WebAssembly. For Blazor WASM integration, see the separate `blazor-wasm-docsie-sample` repository.

## Requirements

- .NET SDK 9.0 or later (works on Mac, Windows, Linux)
- Any modern web browser

## Running the Sample

1. Navigate to the project directory:
   ```bash
   cd DocsieBlazorSample
   ```

2. Run the application:
   ```bash
   dotnet run
   ```

3. Open your browser to:
   - https://localhost:5001/docs (secure)
   - http://localhost:5000/docs (non-secure)

## What This Demonstrates

- **No Authentication**: Uses a public Docsie deployment (deployment_pjsJcYBpAnkhZUe0)
- **Simple Integration**: Just 3 lines of code to embed full documentation
- **Razor Pages**: Server-side rendering with C# (not Blazor WASM)

## Files

- `Pages/Docs.cshtml` - The documentation page with embedded Docsie script
- `Pages/Docs.cshtml.cs` - Code-behind (minimal, no logic needed for basic embedding)

## Adding JWT Authentication

To add JWT authentication for secured deployments:

1. Install JWT package:
   ```bash
   dotnet add package System.IdentityModel.Tokens.Jwt
   ```

2. Update `Docs.cshtml.cs`:
   ```csharp
   using System.IdentityModel.Tokens.Jwt;
   using System.Security.Claims;
   using Microsoft.IdentityModel.Tokens;

   public class DocsModel : PageModel
   {
       public string JwtToken { get; private set; }

       public void OnGet()
       {
           JwtToken = GenerateJwtToken();
       }

       private string GenerateJwtToken()
       {
           var masterKey = "your_master_key_here";
           var key = new SymmetricSecurityKey(System.Text.Encoding.UTF8.GetBytes(masterKey));
           var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

           var token = new JwtSecurityToken(
               expires: DateTime.UtcNow.AddHours(1),
               signingCredentials: credentials
           );

           return new JwtSecurityTokenHandler().WriteToken(token);
       }
   }
   ```

3. Update `Docs.cshtml` script tag:
   ```html
   <script async type="text/javascript"
           src="https://lib.docsie.io/current/service.js"
           data-docsie='docsie_pk_key:deployment_YOUR_DEPLOYMENT_ID,authorizationToken:@Model.JwtToken'>
   </script>
   ```

## Troubleshooting

**Blank page?**
- Check browser console for JavaScript errors
- Verify deployment ID is correct
- Ensure `service.js` (not `styles.js`) is being loaded

**Port already in use?**
- Change port in `Properties/launchSettings.json`
- Or kill existing process: `lsof -ti:5000 | xargs kill -9`

## Why Razor Pages Instead of Blazor WASM?

Blazor WASM components can conflict with external JavaScript frameworks like Docsie's script-reader (which uses Inferno.js). Razor Pages provide clean server-side rendering without DOM lifecycle conflicts.

For Blazor WASM, consider using an iframe or a dedicated Razor page like this example.
