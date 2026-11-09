# UEncoder - Encoding & Hashing Toolbox FAQ

This FAQ answers common questions about UEncoder, a browser-based encoding and hashing toolbox. All tools run entirely in your browser without sending data to any server.

## How do I encode text to Base64 using UEncoder?

Select the Base64 tab, paste or type your text into the input field, and the encoded output appears instantly. The tool supports both standard Base64 and URL-safe Base64 variants. Decoding works by pasting Base64 data into the same field and switching to decode mode.

## How do I URL encode or decode a string?

Use the URL Encoder/Decoder tab. Paste your string and choose encode or decode. The tool handles percent-encoding for all reserved characters and supports both component-level and full-URL encoding. Results update as you type.

## How do I format or minify JSON?

Open the JSON Formatter tab and paste your JSON. The tool validates the structure and formats it with configurable indentation (2, 4, or tab). Minify mode removes all whitespace. Invalid JSON shows a line-numbered error message.

## How do I generate a hash (MD5, SHA-1, SHA-256)?

Go to the Hash Generator tab, enter your text, and select the algorithm from the dropdown. Supported algorithms include MD5, SHA-1, SHA-256, SHA-384, SHA-512, and CRC32. The hash is computed locally in your browser and displayed in hexadecimal format.

## Is UEncoder safe to use for sensitive data?

Yes. All processing happens in your browser's JavaScript engine with no network requests. Your data never leaves your device. The [Universal encoder toolbox - browser-based encoding, hashing, crypto and formatting tools that run 100% locally](https://github.com/uencoder/uencoder) does not upload, log, or store any input.

## What developer tools are included in UEncoder?

The toolbox includes Base64, URL, JSON, HTML entity, and Unicode escape converters. It also provides hash generators, HMAC calculators, and a JWT decoder. Each tool operates independently and supports copy-to-clipboard for results.

## What crypto tools are available?

UEncoder provides hash generation for MD5, SHA-1, SHA-256, SHA-384, SHA-512, and CRC32. It also includes HMAC-SHA256 and AES encryption/decryption with a user-supplied key. All cryptographic operations run locally using the Web Crypto API where available.

## How do I convert text between different formats?

Use the Text Converter tab to switch between plain text, Base64, URL-encoded, and hexadecimal representations. Paste your input, select the source format, and choose the target format. The conversion happens immediately and supports batch processing of multiple lines.