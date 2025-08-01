# Remxd Apple App Site Association Hosting

This repository hosts the Apple App Site Association (AASA) file for Remxd app's Universal Links support.

## What is this?

This repository contains the necessary configuration to host the `apple-app-site-association` file required for iOS Universal Links to work with the Remxd app.

## File Structure

- `/public/.well-known/apple-app-site-association` - The AASA file that iOS checks
- `/vercel.json` - Configuration for proper content-type headers

## Deployment

This repository is deployed to Vercel and served at `links.remxd.ai/.well-known/apple-app-site-association` 