# getSpotPrice

Get spot price of crypto asset

## API Details

- **Method:** `GET`
- **Endpoint:** `https://api.coinbase.com/v2/prices/{cryptoAssetCode}-{fiatCurrency3LetterCode}/spot`

### Path Arguments

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "properties": {
    "cryptoAssetCode": {
      "description": "crypto asset code",
      "type": "string"
    },
    "fiatCurrency3LetterCode": {
      "description": "fiat currency3 letter code",
      "type": "string"
    }
  },
  "required": [
    "cryptoAssetCode",
    "fiatCurrency3LetterCode"
  ],
  "type": "object"
}
```

