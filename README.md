## Project Overview

This project involved building and installing the TensorPass AI Connect WordPress plugin, connecting ChatGPT through AI Wallet, authorizing a website, and testing AI-powered retrieval of WordPress content.

## Technologies Used

- WordPress
- PHP
- Node.js and npm
- Ubuntu on WSL2
- Git and GitHub
- TensorPass AI Connect
- TensorPass AI Wallet
- ChatGPT
- MCP (Model Context Protocol)

## Implementation

1. Cloned the official TensorPass AI Connect repository.
2. Installed dependencies using `npm ci`.
3. Built the project using `npm run build`.
4. Packaged the WordPress plugin.
5. Installed and activated the plugin in WordPress.
6. Created an AI Connect test page.
7. Installed AI Wallet in Microsoft Edge.
8. Connected ChatGPT and authorized the local WordPress website.
9. Tested website-content retrieval using the `search_posts` tool.

## Test Result

**Test question:** What is the name of this website?

**Tool executed:** `search_posts`

**Result:** Wale's WordPress Practice.

The successful response demonstrated that the AI assistant could retrieve information from the WordPress website through the integration.

## Troubleshooting Experience

During implementation, I encountered and resolved:

- An OpenRouter insufficient-credit error.
- ChatGPT device-code authentication requirements.
- AI Wallet website authorization issues.
- Wallet recovery and security setup.

## Skills Demonstrated

- Linux command-line operations
- GitHub repository management
- Node.js dependency management
- Building and packaging plugins
- WordPress configuration
- AI account authentication
- MCP integration testing
- Technical troubleshooting and documentation

## Project Outcome

Successfully built, installed, configured, and tested TensorPass AI Connect with ChatGPT through AI Wallet on a local WordPress environment.

## Version 0.1.30 Upgrade and Validation

After the initial integration test, I created a separate Git worktree for
the v0.1.30 release to preserve my original repository changes.

### Upgrade Process

1. Created a separate worktree for the v0.1.30 Git tag.
2. Installed the release dependencies using `npm ci`.
3. Approved the required dependency installation scripts.
4. Built the project successfully using `npm run build`.
5. Packaged the WordPress plugin using the official packaging script.
6. Backed up the previous WordPress plugin directories outside the active
   plugins directory.
7. Installed and activated the v0.1.30 package in the local WordPress site.

### Additional MCP Tests

Validated the local MCP endpoint:

`http://localhost/wordpress/index.php/wp-json/aiconnect/v1/mcp`

The following tests succeeded:

- `tools/list`: confirmed that the MCP server exposed its available tools.
- `search_posts`: searched WordPress content and returned matching posts.
- `get_post`: retrieved the full content of a WordPress page using its post ID.

The MCP endpoint returned HTTP 200 for the tool-discovery request.

### Test Limitations

WooCommerce variation retrieval was not tested because WooCommerce was not
installed in the local WordPress environment.

The successful tests covered chat interaction, MCP tool discovery, WordPress
content search, and individual post retrieval. They did not constitute
testing of every AI Connect feature.

### Final Upgrade Outcome

Successfully built and installed the v0.1.30 release in the local WordPress
environment. The original repository work and previous plugin backups were
preserved.
