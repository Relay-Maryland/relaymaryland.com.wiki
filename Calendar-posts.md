# Add calendar posts

## Content requirements

Create a yaml file with the following fields:

1. `date` - event date as a date string in the format YYYY-MM-DD, ie: `date: 2024-03-01` for March 1, 2024
2. `title` - event title as a string, short and sweet, ie: `title: Petition Signing`
3. `time` - event time as a string, as concise as possible, ie: `time: 4-7pm`
4. `location` - event location as a string (optional), as concise as possible, ie: `location: Relay Town Hall`

### Example calendar post content

```yml
date: 2024-05-19
title: Covered Dish
time: 4-7pm
location: Check Email

```

## File naming requirements

Name the file as a concatenation of the file's frontmatter's `date` and `title` keys, ie: `2024-03-01 Petition Signing.md`.

The file should be added to src/content/news/.