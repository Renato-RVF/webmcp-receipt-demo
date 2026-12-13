# Testing WebMCP Discovery and Invocation

*Renato V. Ferreira | Technical writing sample*

A browser can load a page even when its WebMCP tool is unavailable. I used a synthetic receipt fixture to check three stages independently: registration, discovery, and invocation. Desktop Chrome completed all three. Claude Duet’s cloud browser loaded the page and stopped at discovery.

## 1. Serve the fixture in desktop Chrome

From the directory containing the synthetic HTML fixture, start a local server:

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/WEBMCP_RECEIPT_FIXTURE_001.html` in Chrome. In my test, the local page reported **“Native WebMCP tool registered.”** The Google Drive preview of the same HTML reported a permissions-policy error, so I continued with the locally served page.

## 2. Discover the tool and verify the receipt

Open the DevTools Console on the fixture tab. This example uses the interface available in the Chrome session I tested on December 13, 2026.

```javascript
const context = document.modelContext;
const tools = await context.getTools();
const tool = tools.find(({ name }) => name === "get_test_receipt");

if (!tool) throw new Error("Tool not discovered");

console.log(await context.executeTool(tool, {
  request_id: "WEBMCP-FIXTURE-001"
}));
console.log(document.querySelector("#calls").value);
```

The tool returned `FIXTURE_ACK`, echoed `WEBMCP-FIXTURE-001`, and included a nonce. The page’s successful-call counter changed from **0 to 1**. The echoed ID tied the receipt to the request, and the counter showed that the fixture recorded one successful invocation.

## 3. Compare the cloud browser result

Claude Duet reported that it loaded the fixture page and saw **“Native WebMCP registration unavailable.”** It did not discover `get_test_receipt`, and the counter stayed at **0**. The experiment covered browser WebMCP. Ordinary HTTPS submissions and remote MCP connectors were outside its scope.

When troubleshooting, check the page’s registration message first, inspect the tool list second, and verify the returned value and call count after invocation. That sequence gives you a specific stage to investigate.

The original HTML fixture is required to rerun the procedure. This repository contains the writing sample.# webmcp-receipt-demo
