# PATCH0100_15-RAILWAY-QUOTESAFE

## What changed
- Runtime env injection now strips surrounding quotes for all env vars.
- Added /health endpoint for Railway checks.

## Why
Quoted env vars and missing health endpoints are common causes of unstable web service on Railway.
