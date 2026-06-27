[Zodiac Oracle](https://apify.com/hanamira/zodiac-oracle?fpr=data)

# Zodiac Oracle

Get horoscopes for all 12 zodiac signs. Daily, weekly, monthly, or yearly cosmic forecasts. Perfect for apps, newsletters, social media bots, and astrology websites.

- **App Developers** - Add horoscope features to your app
- **Newsletter Creators** - Automate daily astrology content
- **Social Media Managers** - Schedule zodiac posts automatically
- **Website Owners** - Display daily horoscopes on your site
- **Chatbot Builders** - Give your bot astrology knowledge

## Features

- **All 12 zodiac signs** - Aries through Pisces
- **Multiple timeframes** - Daily, weekly, monthly, yearly
- **Rich metadata** - Zodiac symbols, elements, date ranges
- **Multiple sources** - Fallback to ensure reliability
- **Clean output** - Structured JSON, no HTML junk

## Input

| Field | Type | Description |
| --- | --- | --- |
| `signs` | array | Zodiac signs to fetch. Use `["all"]` for all 12 signs |
| `timeframe` | string | `today`, `weekly`, `monthly`, or `yearly` |
| `includeMetadata` | boolean | Include symbol, element, date range (default: true) |

## Output

```
{
  "sign": "Aries",
  "symbol": "♈",
  "horoscope": "Today brings exciting opportunities for personal growth...",
  "date": "2024-12-08",
  "timeframe": "today",
  "element": "Fire",
  "dateRange": "March 21 - April 19",
  "source": "horoscope.com",
  "sourceUrl": "https://www.horoscope.com/..."
}
```

## Example Usage

### Get all daily horoscopes

```
{
  "signs": ["all"],
  "timeframe": "today"
}
```

### Get specific signs

```
{
  "signs": ["aries", "leo", "sagittarius"],
  "timeframe": "today"
}
```

### Weekly horoscope for one sign

```
{
  "signs": ["pisces"],
  "timeframe": "weekly"
}
```

## Zodiac Signs

| Sign | Symbol | Element | Dates |
| --- | --- | --- | --- |
| Aries | ♈ | Fire | Mar 21 - Apr 19 |
| Taurus | ♉ | Earth | Apr 20 - May 20 |
| Gemini | ♊ | Air | May 21 - Jun 20 |
| Cancer | ♋ | Water | Jun 21 - Jul 22 |
| Leo | ♌ | Fire | Jul 23 - Aug 22 |
| Virgo | ♍ | Earth | Aug 23 - Sep 22 |
| Libra | ♎ | Air | Sep 23 - Oct 22 |
| Scorpio | ♏ | Water | Oct 23 - Nov 21 |
| Sagittarius | ♐ | Fire | Nov 22 - Dec 21 |
| Capricorn | ♑ | Earth | Dec 22 - Jan 19 |
| Aquarius | ♒ | Air | Jan 20 - Feb 18 |
| Pisces | ♓ | Water | Feb 19 - Mar 20 |

## Pricing

Pay per result - only pay for what you get:

- **Actor start**: $0.00005 per run
- **Per horoscope**: $0.004 per sign

| Request | Results | Cost |
| --- | --- | --- |
| 1 sign | 1 | $0.004 |
| All signs | 12 | $0.05 |
| All signs daily for 30 days | 360 | $1.44 |