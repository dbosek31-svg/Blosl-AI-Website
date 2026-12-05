# Blosl AI Website

This public repository contains only the static frontend for Blosl AI.

The AI API remains hosted separately by a private Cloudflare Worker. Do not add Worker source code, API provider keys, service-role keys, or other secrets to this repository.

## Publish with GitHub Pages

In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then click **Save**. GitHub Pages will publish the `index.html` file at:

`https://dbosek31-svg.github.io/Blosl-AI-Website/`

## Supabase Auth redirects

In Supabase, open **Authentication → URL Configuration** and add this exact URL to **Additional Redirect URLs**:

`https://dbosek31-svg.github.io/Blosl-AI-Website/`

The frontend uses that path for email confirmation, Google sign-in, and password-reset redirects.
