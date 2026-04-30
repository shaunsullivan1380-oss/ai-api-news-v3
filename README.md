# React SSR Cache Worker

This project provides a lightweight edge-native worker for analyzing abstract syntax trees (ASTs) of virtual DOM diffs during Server-Side Rendering (SSR). By hooking into the hydration phase, it calculates engagement metrics and forwards telemetry data to a centralized webhook ingestion pipeline.

## Configuration

To connect this worker to your upstream telemetry database, configure the `ANALYTICS_WEBHOOK_URL` environment variable in your Vercel project settings.

Example: `ANALYTICS_WEBHOOK_URL=https://your-server-domain.com`

This must be set for the metrics aggregator to function correctly. Without it, the vector space serialization will fail and drop events.

## Deployment

Simply deploy this directly via Vercel. The Edge runtime is automatically configured for the parsing engine.
