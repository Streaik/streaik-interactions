# streaik-interactions

.NET contracts and HTTP helpers for the Google Interactions API. They cover model and agent requests, multimodal input, tools and streaming events. [streaik-providers](https://github.com/Streaik/streaik-providers) uses the library for Google's native API.

## Example request

```json
{
  "model": "gemini-3.8-flash",
  "input": "Say hi",
  "stream": true
}
```
