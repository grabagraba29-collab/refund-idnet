# ID reader .NET — In-store refund check

Checks the customer before a cash refund over a limit. Built for ID reader .NET in C#.

Till staff capture a face and match it to the loyalty photo for refunds above the threshold.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Build and run

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

## Related

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

Happy to take fixes — open an issue if something looks off.
