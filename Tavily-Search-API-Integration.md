This guide explains how to use the Tavily Search API with the KOReader Web Browser plugin.

## Overview

Tavily Search is a powerful search engine optimized for LLM agents and applications. It provides high-quality search results with various customization options.

## Getting Started

### 1. Get Your API Key

1. Visit [https://app.tavily.com/](https://app.tavily.com/)
2. Sign up for a free account
3. Navigate to your dashboard to get your API key

### 2. Configure the Plugin

Edit `webbrowser_configuration.lua` and update the Tavily API section:

```lua
tavily_api = {
    name = "tavily_api",
    display_name = "Tavily API",
    base_url = "https://api.tavily.com/search",
    api_key = "tvly-YOUR_API_KEY_HERE", -- Replace with your actual API key
    search_depth = "basic",
    topic = "general",
    max_results = 10,
}
```

### 3. Select Tavily as Your Search Engine

1. Open the Web Browser plugin
2. Tap the settings icon (⚙️) in the search dialog
3. Select "Select Search Engine"
4. Choose "Tavily API"

## Configuration Options

### Search Depth

Controls the latency vs. relevance tradeoff:

- **`basic`** (default): Balanced option (1 API credit)
- **`advanced`**: Highest relevance with increased latency (2 API credits)
- **`fast`**: Lower latency, good relevance (1 API credit)
- **`ultra-fast`**: Minimizes latency (1 API credit)

### Topic

Filter results by category:

- **`general`** (default): Broad, general-purpose searches
- **`news`**: Real-time updates, politics, sports, current events
- **`finance`**: Financial data and market information

### Country Boost

Boost search results from a specific country:

```lua
country = "turkey",  -- or "united states", "brazil", "china", etc.
```

See the [full list of supported countries](https://docs.tavily.com/documentation/api-reference/endpoint/search#body-country) in the Tavily documentation.

### Time Range Filters

Filter results by publish date or last updated date:

```lua
time_range = "week",  -- Options: "day", "week", "month", "year"
```

Or use specific date ranges:

```lua
start_date = "2025-01-01",
end_date = "2025-12-31",
```

### Advanced Options

#### Include LLM-Generated Answer

Get an AI-generated answer to your query:

```lua
include_answer = "basic",  -- or "advanced" for more detailed answers
```

#### Include Raw Content

Get cleaned HTML content from search results:

```lua
include_raw_content = "markdown",  -- or "text" for plain text
```

#### Include Images

Add images to search results:

```lua
include_images = true,
include_image_descriptions = true,  -- Add descriptive text for each image
include_favicon = true,  -- Include favicon URLs
```

#### Domain Filters

Restrict or exclude specific domains:

```lua
include_domains = {"wikipedia.org", "github.com"},  -- Only these domains
exclude_domains = {"example.com"},  -- Exclude these domains
```

## API Credits

- **Basic, Fast, Ultra-Fast**: 1 credit per search
- **Advanced**: 2 credits per search

Free tier includes 1,000 credits per month. Check your usage at [https://app.tavily.com/](https://app.tavily.com/).

## Example Configuration

Here's a complete example configuration for Turkish users:

```lua
tavily_api = {
    name = "tavily_api",
    display_name = "Tavily API",
    base_url = "https://api.tavily.com/search",
    api_key = "tvly-YOUR_API_KEY_HERE",
    search_depth = "basic",
    topic = "general",
    country = "turkey",
    time_range = nil,
    start_date = nil,
    end_date = nil,
    include_answer = false,
    include_raw_content = false,
    include_images = false,
    include_image_descriptions = false,
    include_favicon = false,
    include_domains = {},
    exclude_domains = {},
    max_results = 10,
}
```

## Troubleshooting

### "Missing Tavily Search API key" Error

Make sure you've added your API key to the configuration file:

```lua
api_key = "tvly-YOUR_ACTUAL_API_KEY",
```

### HTTP 401 Unauthorized

Your API key is invalid or missing. Double-check your API key at [https://app.tavily.com/](https://app.tavily.com/).

### HTTP 429 Too Many Requests

You've exceeded your rate limit. Wait a moment before trying again.

### HTTP 432/433 Limit Exceeded

You've reached your monthly credit limit. Upgrade your plan or wait until next month.

## Documentation

For more information, visit:
- [Tavily Search API Documentation](https://docs.tavily.com/)
- [Tavily Dashboard](https://app.tavily.com/)
- [API Reference](https://docs.tavily.com/documentation/search)

## Support

For issues specific to the KOReader integration, please report them on the plugin's GitHub repository.

For Tavily API issues, contact [support@tavily.com](mailto:support@tavily.com).
