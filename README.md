# Kerala Gold Rate API: free JSON for today's 22K, 24K and 18K gold price

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![API](https://img.shields.io/badge/API-live-brightgreen)](https://ponn.in/kerala_gold_rate_today.json)
[![CORS](https://img.shields.io/badge/CORS-enabled-blue)](https://ponn.in/kerala_gold_rate_today.json)

A free JSON API for the **gold rate in Kerala today**: 22K (916), 24K and 18K gold, per gram and per pavan (sovereign, 8 grams), in Indian rupees. It is the same rate shown on [ponn.in](https://ponn.in/), updated during the day whenever the Kerala gold rate changes.

You need no API key and no sign-up, and we set no request limit. Use it for a gold rate widget, a jewellery shop display, a WhatsApp or Telegram bot, a Flutter or Android app, or a personal dashboard.

## Endpoint

    GET https://ponn.in/kerala_gold_rate_today.json

- JSON, UTF-8. Schema: https://ponn.in/kerala_gold_rate_today.schema.json
- CORS is open (`Access-Control-Allow-Origin: *`), so it works from a browser too
- Cached for 60 seconds on Cloudflare's network
- Full documentation: https://ponn.in/free-gold-rate-api

## Example response

```json
{
  "schema_version": 1,
  "currency": "INR",
  "region": "Kerala",
  "timezone": "Asia/Kolkata",
  "grams_per_pavan": 8,
  "rate_date": "2026-12-09",
  "updated_at": "2026-12-09T06:00:12+05:30",
  "rates": {
    "k22": { "per_gram": 12010, "per_pavan": 96080 },
    "k24": { "per_gram": 13107, "per_pavan": 104856 },
    "k18": { "per_gram": 9825,  "per_pavan": 78600 }
  }
}
```

## Fields

| Field | Meaning |
|---|---|
| `rate_date` | The Indian date the rate applies to (YYYY-MM-DD) |
| `updated_at` | When the rate last changed, Indian time (+05:30). Use it to check freshness |
| `rates.k22` | 22 carat (916) gold, the purity of most Kerala jewellery |
| `rates.k24` | 24 carat (999) pure gold |
| `rates.k18` | 18 carat (750) gold |
| `per_gram`, `per_pavan` | Whole rupees for 1 gram and for 1 pavan (8 grams) |

Every field is always present. Amounts are integers in rupees.

## Examples

### cURL
```bash
curl -fsS https://ponn.in/kerala_gold_rate_today.json
```

### JavaScript
```javascript
const res = await fetch("https://ponn.in/kerala_gold_rate_today.json");
if (!res.ok) throw new Error("HTTP " + res.status);   // keep your last good value
const d = await res.json();
console.log(`22K gold in Kerala on ${d.rate_date}: ₹${d.rates.k22.per_gram}/g, ₹${d.rates.k22.per_pavan}/pavan`);
```

### Python
```python
import requests

d = requests.get("https://ponn.in/kerala_gold_rate_today.json", timeout=10).json()
k22 = d["rates"]["k22"]
print(f"22K (916) gold rate in Kerala, {d['rate_date']}: ₹{k22['per_gram']}/g, ₹{k22['per_pavan']}/pavan")
```

### Flutter / Dart
```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

Future<void> fetchGoldRate() async {
  final res = await http.get(Uri.parse('https://ponn.in/kerala_gold_rate_today.json'));
  if (res.statusCode == 200) {
    final d = jsonDecode(res.body);
    print("22K 1 pavan: ₹${d['rates']['k22']['per_pavan']}");
  }
}
```

### PHP
```php
<?php
$d = json_decode(file_get_contents('https://ponn.in/kerala_gold_rate_today.json'), true);
echo "22K gold rate: ₹" . $d['rates']['k22']['per_pavan'] . " per pavan";
```

## FAQ

**How many grams is one pavan?** Eight grams. A pavan is also called a sovereign, so `per_pavan` is the sovereign rate.

**Is 22K the same as 916 gold?** Yes. 916 means 91.6% gold, which is 22 carat.

**How often does the rate change?** Usually once each morning, and sometimes again during the day. Read `updated_at` to see when it last changed.

**Does the price include GST or making charges?** No. It is the price of the gold only. A jewellery bill adds the making charge, 3% GST and the hallmarking fee.

**Can I use it in a commercial app?** Yes, for free. Fetch it from your server and keep the last good value if a request fails. If you show the rate on a website, a link back to [ponn.in](https://ponn.in/) is appreciated.

## Related pages on ponn.in

- [Kerala gold rate today](https://ponn.in/kerala-gold-rate-today)
- [1 pavan gold rate](https://ponn.in/kerala-gold-pavan-rate)
- [Gold jewellery price calculator](https://ponn.in/gold-jewellery-price-calculator)
- [Dubai gold rate today](https://ponn.in/dubai-gold-rate-today)

## License

MIT. Free for personal and commercial use.
