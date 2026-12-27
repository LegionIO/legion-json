# legion-json

JSON wrapper module for the LegionIO framework. Wraps `multi_json` and `json_pure` to provide a consistent JSON interface across all Legion gems and extensions. Automatically uses faster C-extension JSON gems (like `oj`) when available.

## API

```
Legion::JSON
├── .load(string, symbolize_keys: true)          # Deserialize JSON -> Hash (via MultiJson)
├── .dump(object = nil, pretty: false, **kwargs) # Serialize Hash -> JSON (via MultiJson)
├── .parse(string, symbolize_names: true)        # ::JSON.parse with symbolize_names (stdlib)
├── .generate(object)                            # ::JSON.generate (stdlib)
├── .pretty_generate(object)                     # ::JSON.pretty_generate (stdlib)
├── .fast_generate(object)                       # ::JSON.fast_generate (stdlib)
├── InvalidJson                                  # Custom error class
└── ParseError                                   # JSON parse error class
```

## Key Design Patterns

- **Dual API**: `.load`/`.dump` route through MultiJson (adapter abstraction). `.parse`/`.generate`/`.pretty_generate`/`.fast_generate` route through Ruby stdlib `::JSON` directly.
- **Symbolized Keys by Default**: `symbolize_keys: true` is the default for `.load`; `symbolize_names: true` for `.parse`.
- **Keyword Form for dump**: `.dump(pretty: true, foo: 'bar')` — when `object` is nil, `**kwargs` become the data.
- **Auto C-Extension**: If `oj` gem is installed, `multi_json` automatically uses it for performance.
- **Namespace note**: Inside `module Legion`, bare `JSON` resolves to `Legion::JSON`. Use `::JSON` to access stdlib.

## Role in LegionIO

Foundation gem used by nearly every other Legion gem. `legion-settings` depends on it directly for config file parsing. All message serialization flows through this module.
