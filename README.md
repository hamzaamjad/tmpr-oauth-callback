# TMPR OAuth Callback Page

This repository hosts the OAuth callback page for TMPR Health Data Platform.

The page is deployed at https://auth.tmpr.ai and handles OAuth authorization callbacks
from health data providers (Oura, Fitbit, Withings).

## How it works

1. User initiates OAuth flow in the CLI
2. Provider redirects to `https://auth.tmpr.ai/?code=xxx&state=yyy`
3. This page extracts and displays the authorization code
4. User copies the code back to the CLI

## Deployment

This page is automatically deployed via GitHub Pages.
