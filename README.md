# Short Video Analytics MCP

Five tools for YouTube Shorts, Instagram Reels and TikTok, served through the [Apify MCP server](https://docs.apify.com/mcp). This independent collection is maintained by [batumcakar](https://apify.com/batumcakar). The repository contains public connection metadata and synthetic examples. The processing code runs on Apify.

**Connecting is free. Running an analysis costs money.** Each run uses your Apify account. Actor prices range from $0.05 to $0.99 per result, plus platform usage. Check the linked listings for current pricing.

## Connect over Streamable HTTP

Add the following URL as a remote HTTP MCP server in a compatible client. Sign in with your own Apify account through OAuth. Do not paste API keys into chat. Connection alone does not start an analysis.

```text
https://mcp.apify.com?tools=batumcakar/youtube-video-dna-analyzer,batumcakar/video-competitor-intelligence,batumcakar/viral-video-outlier-finder,batumcakar/video-hook-checker,batumcakar/reels-retention-analyzer
```

[Server manifest](server.json) · [Example configuration for clients using the servers key](mcp.json)

## Gemini CLI

```sh
gemini extensions install https://github.com/batumcakar-code/short-video-analytics-mcp
```

Review the requested connection and sign in to Apify through OAuth. Choose either the extension or the remote URL above to avoid duplicate tools.

## Registry

[Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.batumcakar-code%2Fshort-video-analytics-mcp/versions/latest)

## Try a question

> Using the [five sample videos](examples/viral-video-outlier-finder.json), which video reached three times the typical views of its channel?

The [recorded answer](examples/viral-video-outlier-finder-output.json) is Ice, with 1,200 views against a 195-view baseline. You can inspect all recorded results without starting a paid run.

## Choose a tool

Each tool analyzes the data you supply. It does not log in to social platforms. Check the live price before starting. Each completed analysis returns one billable result plus platform usage. Sample runs are also billable. To see an example without running anything, open the corresponding `-output.json` file.

### [Instagram Reels Retention Analyzer](https://apify.com/batumcakar/reels-retention-analyzer)

Find where viewers leave an Instagram Reel. Match the full Insights retention screenshot to speech in the same MP4 or MOV. Get the top three drop-off timestamps, transcript excerpts and losses in percentage points. Requires both files. A Reel link alone cannot supply retention.

Example question: “Which spoken lines coincide with the biggest audience drops in this Reel?”

[Input](examples/reels-retention-analyzer.json) · [Recorded result](examples/reels-retention-analyzer-output.json)

### [Video Hook Checker for Shorts & Reels](https://apify.com/batumcakar/video-hook-checker)

Check the first second of a short video before posting. Upload an MP4 or MOV to measure opening brightness, contrast, frame change and audio delay. Returns technical editing checks for Reels, Shorts or TikTok. No account analytics required.

Example question: “Does my video start with a dark frame or a delay before the audio?”

[Input](examples/video-hook-checker.json) · [Recorded result](examples/video-hook-checker-output.json)

### [Viral Video Outlier Finder](https://apify.com/batumcakar/viral-video-outlier-finder)

Find breakout videos in a YouTube Shorts, Instagram Reels or TikTok export. Supply channel, title and views for at least four videos per channel. Get a ranked list of view multiples versus each channel’s other videos and a flag for 3× outliers. No scraping.

Example question: “Which videos got at least three times the typical views on their own channel?”

[Input](examples/viral-video-outlier-finder.json) · [Recorded result](examples/viral-video-outlier-finder-output.json)

### [Video Competitor Intelligence](https://apify.com/batumcakar/video-competitor-intelligence)

Compare two or more creator channels using exported YouTube, Instagram or TikTok post data. Supply channel, topic, views, likes and comments. Returns median views, share of sample views, interactions per 1,000 views and strongest topics. Does not fetch profiles.

Example question: “Which competitor has the highest median reach, and which topics perform best for each channel?”

[Input](examples/video-competitor-intelligence.json) · [Recorded result](examples/video-competitor-intelligence-output.json)

### [YouTube Video DNA Analyzer](https://apify.com/batumcakar/youtube-video-dna-analyzer)

Explore which editing choices correlate with YouTube Shorts average percentage viewed. Submit 8–500 videos with duration, word count, opening length, cuts and average percentage viewed. Returns Spearman correlations and top-quartile comparisons. No channel login.

Example question: “Do my faster edits or shorter openings correlate with higher average percentage viewed?”

[Input](examples/youtube-video-dna-analyzer.json) · [Recorded result](examples/youtube-video-dna-analyzer-output.json)

## Read results

When a tool returns a run ID, check its status with get-actor-run. Read the default dataset using get-dataset-items with that run ID. Do not start another analysis to retrieve results. For retention, use get-key-value-store-record with the run ID and key REPORT or OUTPUT.


## Data and access

Use only media and metrics you are allowed to process. Files and results are stored in your Apify account according to its retention settings. Use the Apify file picker or an accessible Apify record URL. Keep private links out of public issues and logs. Review [Apify’s privacy policy](https://apify.com/privacy-policy) and the policies of your MCP client before sending data.

The two video examples refer to synthetic media built into the tools. For actual analysis, replace both sample filenames for the retention tool, or the video filename for the hook checker. These tools do not retrieve private analytics from a social media link.

## Compatibility

The connection uses remote MCP with OAuth. All five tools share the same server URL. Preserve the entire query string when configuring your client. Some clients also display Apify’s run-management tools.
