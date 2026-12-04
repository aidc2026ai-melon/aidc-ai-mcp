# AIDC-AI.IO MCP Connector

Connect your team's tools to AIDC for AI data center capacity, power, cooling and layout reviews. Results support early project planning. An engineer reviews project assumptions and deliverables before use.

## Connect

For an MCP client that supports OAuth, add `https://aidc-ai.io/api/mcp/oauth` as a remote server and sign in with your AIDC account. For an approved server integration, use `https://aidc-ai.io/api/mcp` with your registered AIDC key in the Authorization header. Keep the key in your client's secret storage.

The authenticated server advertises the tools available to your connection. The examples in this repository demonstrate an authenticated design request. Set `AIDC_API_KEY` in your environment before running `node design.example.js` or `bash design.curl.sh`.

## Project enquiries

For integration access, project support or API documentation, [contact AIDC](https://aidc-ai.io/contact). [Product overview](https://aidc-ai.io/).

## License

The connector configuration and examples use the [MIT License](LICENSE). The design engine and reference catalogs remain proprietary.
